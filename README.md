# Midproxy

Midproxy is an HTTP/HTTPS forward proxy that detects Cloudflare challenges and coordinates browser-based clearance solving. It combines TLS interception, bounded request retries, upstream proxy failover, distributed rate limiting, response caching, and asynchronous solver workers.

HTTP requests enter the forwarding pipeline without tunneling. HTTPS `CONNECT` tunnels are terminated with dynamically generated certificates so the proxy can inspect, route, cache, retry, and solve requests through the same pipeline.

## Architecture

```mermaid
flowchart LR
    Client[HTTP client] --> Proxy[Midproxy]
    Proxy --> MITM[HTTP and TLS interception]
    MITM --> Guard[Rate limit and cache]
    Guard --> Forward[Retrying forwarder]
    Forward --> Pool[Upstream proxy pool]
    Pool --> Origin[Target origin]

    Guard <--> Redis[(Valkey / Redis)]
    Forward -->|challenge job| Redis
    Redis -->|stream:solve| Worker[Solver workers]
    Worker --> Browser[Browser pool]
    Browser --> Origin
    Worker -->|cookies and browser identity| Redis
```

### Interception and Forwarding Model

Midproxy exposes one forward-proxy endpoint for both HTTP and HTTPS traffic. Plain HTTP requests enter the request pipeline immediately. For HTTPS, Midproxy accepts `CONNECT`, generates and caches a certificate for the requested host, completes a TLS handshake with the client, and parses the decrypted requests carried by that connection.

After interception, both protocols follow the same policy: rate-limit by client IP, check the response cache, choose an upstream route, and forward with a browser-like TLS profile. A solve result binds clearance cookies, user agent, and the upstream proxy used by the browser; subsequent requests reuse that proxy so Cloudflare sees a consistent network and browser identity.

The generated certificate authority exists only in process memory and changes on restart. Clients must accept that CA (or disable certificate verification during local testing) for HTTPS interception. Midproxy is therefore intended for controlled clients and environments, not as a transparent public proxy.

### Upstream Selection and Fault Handling

The upstream manager selects configured proxies in round-robin order. Each upstream has an independent circuit breaker:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure threshold reached
    Open --> HalfOpen: reset timeout elapsed
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
```

A successful request closes the circuit and clears its failure count. Transport failures increment the count and may open the circuit. Replayable requests retry with exponential backoff capped by `retry_max_delay`; each attempt resolves the route again, allowing another healthy upstream to be selected. Bodies larger than 1 MiB that cannot be recreated are forwarded once to avoid duplicating a partial or non-repeatable write.

Cloudflare challenge responses are handled separately from transport failures. If stored clearance data was used, Midproxy retries before invalidating it and requesting a fresh solve. Without usable clearance data, Midproxy queues a solve job and returns `503 Service Unavailable` with `Retry-After`; it does not hold the client connection open while a browser solves the challenge.

### Shared Redis Coordination

Valkey or Redis is the shared coordination layer for proxy instances and solver workers.

| Key space | Purpose |
| --- | --- |
| `cache:{method}:{url}` | Serialized cacheable response with a bounded TTL |
| `rl:{clientIP}` | Fixed-window request counter |
| `rl:tb:{clientIP}` | Token-bucket state |
| `solving:{domain}` | Expiring domain solve lock whose value is the active job ID |
| `stream:solve` | Reliable solve-job stream consumed by the `solvers` group |
| `cookies:{domain}` | Rotating list of clearance results |
| `retry:{jobID}` | Expiring solver retry counter |
| `queue:dead` | Jobs that exhausted solver retries |

The domain lock deduplicates normal solve requests across proxy instances. Its remaining TTL becomes the client's retry delay when another solve is already active. Solver workers verify that a stream job still owns the domain lock before launching a browser, so superseded jobs are acknowledged without doing stale work.

Rate limiting supports fixed-window and token-bucket strategies. Redis errors fail open so loss of the coordination store does not turn the limiter into a proxy-wide outage. Other Redis-backed features degrade independently: cache misses fall through to forwarding, while solve jobs cannot be coordinated until Redis is available.

### Challenge Solver

Solver workers consume one job at a time from a Redis Streams consumer group and process jobs concurrently through a shared browser pool. The pool creates at most `MAX_BROWSERS` browser processes, permits at most `MAX_TABS` active pages per browser, queues excess acquisitions, and closes idle browsers in the background.

Each browser is launched with one round-robin upstream proxy. The worker navigates to the challenged URL, waits for `cf_clearance`, captures all available cookies and the browser user agent, then stores that identity together with the browser's proxy URL. Failed jobs are acknowledged and requeued with the same job ID. Once `MAX_JOB_RETRIES` is reached, the job and its final error are moved to `queue:dead` for inspection.

### Supported Behavior

| Area | Behavior |
| --- | --- |
| Proxy protocols | HTTP forwarding and HTTPS `CONNECT` interception |
| Upstream routing | Direct connection or round-robin proxy selection |
| Fault handling | Per-upstream circuit breaker and capped exponential retry |
| Challenge handling | Detection of Cloudflare `403`/`503` challenge pages |
| Solve coordination | Domain deduplication, Redis Streams consumer group, stale-job rejection |
| Browser capacity | Reusable browser pool, tab limits, waiter queue, idle cleanup |
| Caching | Eligible `GET 200` responses with configurable and origin-bounded TTL |
| Rate limiting | Per-client-IP fixed window or token bucket |
| Operations | `/healthz`, graceful proxy shutdown, solver dead-letter queue |

Authentication, access-control lists, persistent CA management, transparent proxying, WebSocket tunneling, distributed circuit-breaker state, and automatic dead-letter replay are not implemented.

## Data Flow

### Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Midproxy
    participant R as Redis
    participant U as Upstream manager
    participant O as Origin

    C->>P: HTTP request or HTTPS CONNECT
    opt HTTPS
        P-->>C: 200 Connection Established
        P->>C: TLS handshake with host certificate
    end
    P->>R: Apply client-IP rate limit
    alt Limit exceeded
        P-->>C: 429 Too Many Requests
    else Allowed
        P->>R: Look up cached GET response
        alt Cache hit
            R-->>P: Status, headers, and body
            P-->>C: Cached response
        else Cache miss or bypass
            P->>U: Resolve clearance-bound or healthy route
            U->>O: Forward request
            O-->>U: Origin response
            U-->>P: Status, headers, and body
            P->>R: Cache eligible response
            P-->>C: Origin response
        end
    end
```

Cache lookup is bypassed for non-`GET` requests and requests carrying authorization, cookies, or explicit no-cache directives. Responses are cached only when they are successful and do not contain `Set-Cookie`, `Vary`, private, no-store, no-cache, or zero max-age directives. A positive origin `s-maxage` or `max-age` may shorten, but never extend, the configured cache TTL.

### Retry and Challenge Flow

```mermaid
flowchart TD
    Start[Forward request] --> Result{Result}
    Result -->|Transport error| Fail[Record upstream failure]
    Fail --> Replay{Request replayable and attempts remain?}
    Replay -->|Yes| Wait[Backoff and select route again]
    Wait --> Start
    Replay -->|No| BadGateway[Return 502]

    Result -->|Normal response| Success[Record success]
    Success --> Return[Cache if eligible and return]

    Result -->|Cloudflare challenge| HasIdentity{Clearance identity used?}
    HasIdentity -->|Yes, attempts remain| Wait
    HasIdentity -->|No or exhausted| Queue[Acquire domain lock and enqueue solve]
    Queue --> Solving[Return 503 with Retry-After]
```

Retries occur inside one request handler, and each forwarding attempt shares its 30-second request context. Backoff sleeps are not context-aware. A timeout after the origin accepted a non-idempotent request can still be ambiguous; callers should use idempotency controls appropriate to the target service.

### Solver Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Midproxy
    participant R as Redis
    participant W as Solver worker
    participant B as Browser pool
    participant O as Origin

    P->>R: SET NX solving:{domain} = jobID
    alt Solve already active
        R-->>P: Lock exists with remaining TTL
        P-->>C: 503 and Retry-After
    else Lock acquired
        P->>R: XADD stream:solve
        P-->>C: 503 and Retry-After
        W->>R: XREADGROUP job
        W->>R: Verify job owns domain lock
        W->>B: Acquire browser tab
        B->>O: Navigate through selected proxy
        O-->>B: Clearance cookies
        B-->>W: Cookies, user agent, and proxy
        W->>R: Store cookies:{domain}
        W->>R: XACK job
    end

    C->>P: Retry request later
    P->>R: Rotate clearance result
    P->>O: Forward with matching identity and proxy
    O-->>P: Non-challenge response
    P-->>C: Response
```

If solving fails, the worker acknowledges the current stream message before requeueing it. This avoids leaving that delivery pending while preserving the logical job ID and domain lock. Exhausted jobs enter the dead-letter list; the solve lock expires independently according to `solver.timeout`.

## Getting Started

### Installation

Requirements:

- Docker with Docker Compose for the complete deployment.
- Go 1.26.1 or newer for local proxy development.
- Node.js and pnpm 10 for local solver development.
- A client such as `curl` that supports forward proxies.

```bash
git clone https://github.com/william1nguyen/midproxy.git
cd midproxy
cp configs/config.example.yaml configs/config.yaml
cp solver/.env.example solver/.env
```

### Configuration

Configure the proxy in `configs/config.yaml`:

```yaml
port: 8080

proxies:
  - http://user:pass@proxy1:8080
  - http://user:pass@proxy2:8080

solver:
  enabled: true
  timeout: 90s

redis:
  address: localhost:6379
  password: redis
  db: 1

fetch:
  timeout: 30s
  max_retries: 3
  retry_base_delay: 1s
  retry_max_delay: 8s

circuit:
  failure_threshold: 5
  reset_timeout: 30s

cache:
  enabled: true
  ttl: 5m

rate_limit:
  strategy: window
  max_requests: 30
  window: 1m
  bucket_size: 10
  refill_rate: 5
```

`strategy` accepts `window` or `token_bucket`. Fixed-window mode uses `max_requests` and `window`; token-bucket mode uses `bucket_size` and `refill_rate` in tokens per second. An empty `proxies` list enables direct origin connections. The proxy requires Redis at startup even when cache and solving are disabled.

Configure solver workers in `solver/.env`:

```dotenv
REDIS_URL=redis://:redis@localhost:6379/1
PROXY_LIST=http://user:pass@proxy1:8080,http://user:pass@proxy2:8080
HEADLESS=false
MAX_BROWSERS=3
MAX_TABS=3
IDLE_TIMEOUT=300000
CLEARANCE_TIMEOUT=30000
NAVIGATION_TIMEOUT=60000
MAX_JOB_RETRIES=3
```

Solver time values are in milliseconds. `PROXY_LIST` should correspond to the proxy routes available to Midproxy because a solved identity remains bound to the route used by its browser.

### Running Midproxy

Start the complete deployment:

```bash
docker compose -p midproxy up -d
```

Verify the proxy and forward an HTTP request:

```bash
curl http://localhost:8080/healthz
curl -x http://localhost:8080 http://example.com
```

For HTTPS interception, the client must trust Midproxy's current in-memory CA. `curl -k` disables certificate verification and is suitable only for local testing:

```bash
curl -k -x http://localhost:8080 https://example.com
```

Run the components locally with Valkey or Redis already available:

```bash
make dev
```

In another terminal:

```bash
make solver-dev
```

### Testing

Run the proxy and solver test suites:

```bash
make test
```

Run each suite independently:

```bash
make test-proxy
make test-solver
```

Run all linters:

```bash
make lint
```

The proxy suite covers HTTP and HTTPS interception, cache policy, rate limiting, replay-safe retries, circuit-breaker transitions, solve locking, and Redis-backed storage. The solver suite covers queue processing, retries and dead-letter handling, browser-pool capacity, cookie persistence, and stale-job rejection.
