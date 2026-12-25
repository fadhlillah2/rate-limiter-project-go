# Rate Limiter Service

A rate limiter in Go, usable as a library, as `net/http` middleware, or through a small demo
server. It implements fixed window, sliding window log, and token bucket algorithms in memory,
plus a Redis limiter for sharing request counts between instances.

## Running the server

Requires Go 1.24.7 or higher.

```bash
git clone https://github.com/fadhlillah2/rate-limiter-project-go.git
cd rate-limiter-project-go
go build -o rate-limiter-server ./cmd/server

# Default: fixed window, 10 requests per minute
./rate-limiter-server

./rate-limiter-server -limit 50 -window 1m -algorithm sliding_window_log
./rate-limiter-server -limit 100 -window 1m -algorithm token_bucket

# Counts shared through Redis
./rate-limiter-server -redis localhost:6379 -limit 100 -window 1m
```

| Flag | Description | Default |
|------|-------------|---------|
| `-port` | Server port | `8080` |
| `-algorithm` | `fixed_window`, `sliding_window_log` or `token_bucket` | `fixed_window` |
| `-limit` | Request limit per window | `10` |
| `-window` | Window size as a Go duration, such as `1m` or `1h` | `1m` |
| `-redis` | Redis address; empty means in-memory | empty |

With `-redis` set, the server always uses the Redis sliding window and ignores `-algorithm`.
With `token_bucket`, the server sets the bucket capacity to twice `-limit`.

With Docker:

```bash
docker build -t rate-limiter .
docker run -p 8080:8080 rate-limiter

# Server and Redis together
docker compose up
```

The image and the compose file both set the limit to 100 requests per minute.

## Endpoints

| Endpoint | Description | Rate limit key |
|----------|-------------|----------------|
| `GET /` | Service info | none |
| `GET /health` | Health check | none |
| `GET /api/public` | Sample response | client IP |
| `GET /api/data` | Sample response | client IP |
| `GET /api/protected` | Sample response | `X-API-Key` header, or client IP if absent |
| `POST /api/admin/limits` | Set a custom limit for a key | none |
| `POST /api/admin/reset` | Reset the count for a key | none |

```bash
curl -i http://localhost:8080/api/public

curl -X POST http://localhost:8080/api/admin/limits \
  -d '{"key":"user123","limit":50,"window":"1m"}'

curl -X POST http://localhost:8080/api/admin/reset -d '{"key":"user123"}'
```

Allowed responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and, except with the token
bucket, `X-RateLimit-Reset` (a Unix timestamp). Rejected requests get status 429, a `Retry-After`
header in seconds, and this body:

```json
{"error":"rate limit exceeded","retry_after":60}
```

## Using the library

Import `pkg/ratelimiter` and `pkg/middleware` from `github.com/fadhlillah2/rate-limiter-project-go`:

```go
limiter := ratelimiter.NewTokenBucketLimiter(&ratelimiter.Config{
	DefaultLimit: &ratelimiter.Limit{
		RequestsPerWindow: 100, // refill rate
		WindowSize:        time.Minute,
		BurstSize:         200, // bucket capacity
	},
})
defer limiter.Close()

limit := middleware.New(&middleware.Config{
	Limiter:      limiter,
	KeyExtractor: middleware.APIKeyExtractor("X-API-Key"),
})

hello := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
	w.Write([]byte("Hello, World!"))
})
http.Handle("/api", limit.Handler(hello))
http.ListenAndServe(":8080", nil)
```

`NewFixedWindowLimiter` and `NewSlidingWindowLimiter` take the same config. `NewRedisLimiter`
also takes a `RedisConfig`. Outside HTTP, call `Allow(ctx, key)` or `AllowN(ctx, key, n)`.

A key extractor is any `func(*http.Request) string`. The middleware package provides extractors
for IP, API key, path, and user ID from the request context, and `CompositeKeyExtractor` to
combine them. `Config.OnLimit` replaces the default 429 response.

Runnable programs are in [examples](examples/README.md).

## Design

All limiters implement the `RateLimiter` interface in `pkg/ratelimiter/interface.go`, so the
middleware does not depend on a particular algorithm.

| Algorithm | State per key | Behavior |
|-----------|---------------|----------|
| Fixed window | One counter | Can admit up to twice the limit around a window boundary |
| Sliding window log | One timestamp per allowed request | No boundary effect, more memory |
| Token bucket | Token count and last refill time | Refills continuously, allows bursts up to capacity |

- The in-memory limiters keep keys in a `sync.Map` with a mutex per key.
- The Redis limiter does its check and update in one Lua script, so concurrent instances cannot
  both take the last slot. It uses a sliding window log in a sorted set. A fixed window variant
  is available through `AllowWithFixedWindow`.
- Redis keys have the form `ratelimit-v2:<hex(namespace)>:<hex(key)>:`, followed by `sliding` or
  `fixed:<window-index>`. Hex encoding keeps colons and glob characters in a key from matching
  another key during `Reset`. `RedisConfig.KeyPrefix` sets the namespace.
- Counters in the older `ratelimit:` format are neither read nor migrated. Old and new versions
  running side by side enforce separate quotas.

## Tests

```bash
go test ./...
go test -race ./...
go test -bench=. ./pkg/ratelimiter/...
```

Redis tests run against miniredis, so no Redis server is needed. CI runs the tests, the race
detector, and a coverage report on pushes and pull requests.

## Limitations

- The admin endpoints have no authentication, and `/api/protected` accepts any API key value.
- The IP extractor trusts `X-Forwarded-For` and `X-Real-IP`. Without a proxy that overwrites
  them, a client can change its key at will.
- If the limiter returns an error, for example when Redis is unreachable, the middleware
  responds with 500 instead of letting the request through.
- Limits set with `SetLimit` or the admin endpoint live in process memory, even with Redis, so
  each instance needs them set separately.
- The Redis limiter uses each instance's own clock and assumes the clocks are synchronized.
- In-memory state is lost on restart. The fixed window and token bucket limiters do not evict
  idle keys.

## License

MIT License.

## Acknowledgments

- Inspired by various rate limiting implementations and algorithms
- Built as part of DoitPay backend take-home assessment
- Thanks to the Go community for excellent tooling and libraries
