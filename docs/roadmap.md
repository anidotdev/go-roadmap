# Go Backend Roadmap: Zero to Production-Grade in 8 Weeks

Nov 30, 2026 · @Animesh

## How this roadmap works

This is an 8-week plan at about 25 hours a week (3 hours on weekdays, 5 on each weekend day). It takes you from zero Go to building, testing, containerizing and deploying a real API with the tools Go teams use today. If you have fewer hours, stretch it to 12 weeks, but never skip a checkpoint.

An honest limit first: eight weeks gets you production-grade fundamentals. Senior judgment comes from running a service under real traffic, which the capstone starts but cannot finish.

| Days | Focus | You ship |
| --- | --- | --- |
| Weekend before | Setup and toolchain | A module that builds, tests and lints |
| 1-14 | Core language | Project 1: `taskctl`, a tested command-line task manager |
| 15-24 | Concurrency, context, `net/http` | Project 2: `pulsecheck`, a concurrent URL monitor with a plain `net/http` API |
| 25-31 | Echo v5 APIs | Project 3, part 1: `linkbox`, a bookmarks API on Echo |
| 32-38 | PostgreSQL with pgx, migrations, sqlc | Project 3, part 2: the same API on Postgres |
| 39-45 | Testing, `slog`, config, observability | Project 3, part 3: tests, structured logs, metrics, traces |
| 46-56 | Auth, security, Docker, CI, deployment | Project 4: `relay`, a webhook delivery service with a public URL |

### The four rules

1. **Type every line yourself.** The AI explains, quizzes and reviews. It does not write your solutions. Copy-pasting is why people finish courses and still cannot build.
2. **Official docs first, AI second, YouTube last.** Docs are free, correct and current. Use video only when a concept will not click from text.
3. **Every phase ends with a checkpoint.** If you cannot do it from a blank file without help, repeat the phase's mini-exercises.
4. **One Git repo per project, committed daily.** A visible commit history is your portfolio.

### The loop for every topic

1. Read the linked official page (20 to 30 minutes).
2. Ask an AI to quiz you on it (prompts are in the AI tutor section near the end).
3. Build the mini-exercise from a blank file.
4. Break it on purpose: pass nil, cancel the context, kill the database. Read the error you get.

When you are stuck for 30 minutes, ask the AI for a hint, not the answer. Then ask it to explain why your first attempt failed.

### The weekly rhythm

| Block | Weekday (3 hours) | Weekend (5 hours) |
| --- | --- | --- |
| First | 30 min reading the official docs, notes in your own words | 60 min reviewing the week's notes and weak spots |
| Second | 90 min building from a blank file | 3 hours on the current project |
| Third | 30 min writing tests and breaking the code | 60 min tests, refactor and README |
| Last | 30 min AI quiz, commit, one-line journal entry | 30 min demo to yourself, plan next week |

Every Sunday, answer three questions in your journal: what can I build without help, what still feels fuzzy, and what did I avoid because it was uncomfortable? The third answer is next week's first task.

### What "done" looks like

You are not done because you watched the video. You are done when you can:

- Build the day's exercise from an empty file with the docs closed.
- Explain the tradeoff behind the API you used, not just its syntax.
- Read a stack trace and form a hypothesis before asking AI.
- Write a test that fails for the right reason, then make it pass.
- Review your own diff and find at least one thing to improve.

## The stack you will learn

You will use the standard library wherever it is good enough and add a third-party library only where the whole industry does. Go 1.27 came out in August 2026, and the Go team supports only the two newest major releases, so install the latest.

| Layer | Pick | Why this one |
| --- | --- | --- |
| Language | Go 1.27 | Current release; adds generic methods, `encoding/json/v2`, and a `uuid` package in the standard library |
| HTTP fundamentals | `net/http` with the Go 1.22+ `ServeMux` | Method and path-wildcard routing (`GET /users/{id}`) is built in; learn it before any framework |
| HTTP framework | Echo v5 | v5 is the current major; v4 gets security and bug fixes only until 2026-12-31 |
| Postgres driver | pgx v5 with `pgxpool` | The standard choice; the pool is built for concurrent servers |
| Query layer | sqlc | You write SQL, it generates type-safe Go; supports pgx v5 directly |
| Migrations | goose | Plain SQL files, embeddable in your binary |
| Logging | `log/slog` | Structured logging in the standard library |
| Config | Environment variables read into a struct | Twelve-factor style, no library needed |
| Validation | `go-playground/validator` | Plugs into Echo's binder |
| Testing | `testing`, `httptest`, `testify`, testcontainers-go | Real Postgres in a throwaway container instead of mocks |
| Auth | `golang-jwt/jwt/v5` and `x/crypto` (argon2id) | Standard JWT and password hashing |
| Observability | `echo-otel/v5`, `otelpgx`, Prometheus | Official OpenTelemetry middleware and real metrics |
| Background jobs | River | Transactional jobs in Postgres; no Redis to operate for the capstone |
| Load testing | k6 | Scriptable load tests with pass/fail thresholds |
| Security | `govulncheck`, OWASP cheat sheets | Known vulnerabilities and the mistakes that cause them |
| API contract | OpenAPI 3.1, `oapi-codegen` (optional) | A machine-readable contract and generated types |
| Quality | `go vet`, `gofmt`, `golangci-lint`, race detector | Catches bugs before review |
| Shipping | Docker multi-stage build, GitHub Actions | Small image, automatic tests on every push |

### Versions move, so check

The versions above are current as of November 2026. Before you install, check the release page for the library you are about to add. Pin versions in `go.mod`, read the changelog before a major upgrade, and never paste a tutorial's `go get` line without checking which major version it installs. Most broken tutorials are not wrong about the concept; they are wrong about the version.

### Echo v5 warning

Almost every YouTube tutorial teaches Echo v4. In v5 the handler signature is `func(c *echo.Context) error` (a pointer to a struct), where v4 used an `echo.Context` interface. When tutorial code does not compile, that is usually why. The Echo repository has an `API_CHANGES_V5.md` file listing every difference; keep it open through the Echo phase.

## The wider Go backend toolbox

You do not need to learn all of these in eight weeks. You do need to know what exists, what problem each one solves, and when the standard library or your current stack is already enough. Frameworks are interchangeable; the concepts are not.

| Tool | What it is | When you will meet it | Learn it now? |
| --- | --- | --- | --- |
| `chi` | A small router that is fully compatible with `net/http` | When a team wants routing without a framework | Read one example; you already know the concepts from Echo |
| Gin | The most popular Go web framework | In job listings and existing codebases | No; learn after Echo if a job requires it |
| Fiber | A framework built on `fasthttp`, not `net/http` | High-throughput APIs, but different tradeoffs | No; know that it is not `net/http`-compatible |
| Connect / gRPC | Typed service-to-service RPC over HTTP/2 | Microservices, internal APIs, streaming | After the roadmap; it is a natural next step |
| `oapi-codegen` | Generates Go types and clients from OpenAPI | Contract-first APIs and client SDKs | Optional in Phase 3; useful in the capstone |
| Cobra | CLI command and flag framework | `taskctl` and every serious Go CLI | Read it for Project 1 if `flag` feels limiting |
| Wire / Fx | Compile-time or runtime dependency injection | Large codebases with many constructors | No; manual constructor injection is enough here |
| Viper / Koanf | Config loading from files, env and flags | When config outgrows environment variables | No; env plus a struct is enough for this roadmap |
| `sqlx` | `database/sql` helpers with struct scanning | Existing codebases that do not use sqlc | Know the tradeoff; do not add it to the capstone |
| GORM / ent | ORMs and schema-as-code | CRUD-heavy products and teams that prefer them | No; learn SQL and sqlc first |
| Redis / `go-redis` | Cache, rate limiter, ephemeral queue, locks | When Postgres is the wrong tool for the access pattern | After the roadmap; the capstone uses Postgres only |
| River | Transactional job queue in Postgres | Background work that must commit with your data | Yes, in the capstone |
| Asynq | Redis-backed job queue | High-throughput jobs when Redis is already running | Know it exists; River fits this stack better |
| NATS JetStream | Lightweight messaging and streaming | Event-driven services and fan-out | After the roadmap |
| Kafka (`franz-go`) | Durable, partitioned event log | High-volume event pipelines | After the roadmap |
| `testify` | Assertions and test suites | Every Go test file after Phase 1 | Yes |
| `mockery` / `gomock` | Generated mocks | Codebases that mock interfaces heavily | No; prefer small fakes until a real need appears |
| `testcontainers-go` | Real dependencies in Docker for tests | Postgres integration tests | Yes, in Phase 4 |
| `golangci-lint` | Aggregated linters | CI and local pre-commit | Yes |
| `govulncheck` | Reports known vulnerabilities in code and dependencies | CI and before every deploy | Yes |
| `air` | Live reload for local development | Long coding sessions | Optional |
| Delve (`dlv`) | The Go debugger | When `fmt.Println` is not enough | Learn one session in Phase 2 |
| k6 | Load testing with JavaScript scenarios | Before you call a service production-ready | Yes, in Phase 5 |
| Prometheus / Grafana | Metrics storage, queries and dashboards | Production operations | Yes, in Phase 5 |
| OpenTelemetry / Jaeger / Tempo | Traces and telemetry pipeline | Debugging slow requests across services | Yes, in Phase 5 |
| Caddy / Traefik / Nginx | Reverse proxy and TLS termination | Deploying to a VPS | Read one Caddy example in Phase 6 |
| Kubernetes / Terraform | Container orchestration and infrastructure as code | When one server is no longer enough | After the roadmap |

The rule: learn the problem first, then the tool. If you cannot explain why a library exists, you are not ready to add it.

## Phase 0: Setup (before Week 1, one weekend)

By the end of this phase you have a Go module on GitHub that builds, tests, formats and lints, and you know what each of those commands does.

1. **Install Go** from [go.dev/dl](https://go.dev/dl/), then run `go version` and `go env GOPATH GOMODCACHE`.
2. **Set up your editor.** VS Code with the official Go extension is enough; it installs `gopls`, the language server. Turn on format-on-save so `gofmt` runs automatically.
3. **Install Docker** (Docker Desktop, or Docker Engine on Linux). You need it from the database phase for Postgres.
4. **Install golangci-lint** using the instructions on its official site, so linting is ready before Project 1.
5. **Do the official setup tutorial:** [Get started with Go](https://go.dev/doc/tutorial/getting-started), then [Add a test](https://go.dev/doc/tutorial/add-a-test).
6. **Create a GitHub repo** called `go-roadmap-notes` and commit one file per day with a one-line note on what you learned.
7. **Install the supporting tools** you will meet later: `psql` (the Postgres client), `k6`, `delve`, and `govulncheck`. You do not need to master them today; just make sure they run.
8. **Write a `Makefile`** with `run`, `test`, `lint` and `build` targets. You will retype these commands hundreds of times; make them one word.
9. **Create `.gitignore`** with the usual Go entries: binaries, `cover.out`, `.env`, editor folders.

Run these five commands until they feel boring: `go mod init`, `go run .`, `go build ./...`, `go test ./...`, `go vet ./...`.

### Checkpoint

- You can explain what `go.mod` and `go.sum` are for.
- You can explain the difference between `go run` and `go build`.
- You can create a new module from an empty folder in under two minutes.
- `make test` and `make lint` work from a clean checkout.

## Phase 1: Core language (Days 1-14)

In 14 days you learn the whole language you need for backend work: types, slices and maps, structs and interfaces, errors, generics, packages, I/O and testing. Days 1 to 11 are one topic a day; days 12 to 14 are Project 1.

Your two main free sources, used side by side:

- [A Tour of Go](https://go.dev/tour/) and [Go by Example](https://gobyexample.com/) for syntax, one small runnable page per idea.
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) (a free online tutorial, not a paid book) for the same concepts through test-driven exercises. Do its Go Fundamentals chapters in order alongside the table below.

| Day | Topic | Learn from | Build from a blank file |
| --- | --- | --- | --- |
| 1 | Variables, types, zero values, `if`, `switch`, `for` (including ranging over ints and functions) | Tour of Go: Basics and Flow control | Temperature converter, FizzBuzz, prime sieve |
| 2 | Functions, multiple returns, closures, `defer`, `panic` and `recover` | Go by Example: Functions, Closures, Defer, Panic | A `retry(n, fn)` helper; a `defer`-based cleanup demo |
| 3 | Arrays, slices (length, capacity, `append` gotchas), maps, the `slices` and `maps` packages | Go blog: [Go Slices: usage and internals](https://go.dev/blog/slices-intro) | Word-frequency counter; dedupe-and-sort helper |
| 4 | Strings, runes, bytes, `strconv`, `fmt` verbs | Go blog: [Strings, bytes, runes and characters](https://go.dev/blog/strings) | Caesar cipher; Unicode-safe palindrome checker |
| 5 | Structs, methods, pointer versus value receivers, embedding | Tour of Go: Methods; Learn Go with Tests: Structs, methods and interfaces | `Stack` and `Queue` types; a value-receiver bug you cause on purpose, then fix |
| 6 | Interfaces, `io.Reader` and `io.Writer`, small interfaces, "accept interfaces, return structs" | Tour of Go: Interfaces; Learn Go with Tests: Dependency injection | Count lines from a file, a string and stdin with one function |
| 7 | Errors as values: `%w` wrapping, `errors.Is`, `errors.As`, `errors.Join` | Go blog: [Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors) and [Errors are values](https://go.dev/blog/errors-are-values) | A config parser that returns typed errors the caller can branch on |
| 8 | Generics: type parameters, constraints, and when not to use them | Official tutorial: [Getting started with generics](https://go.dev/doc/tutorial/generics) | Generic `Map`, `Filter` and `Set[T]` |
| 9 | Packages, modules, `internal/`, exported names, project layout | [Organizing a Go module](https://go.dev/doc/modules/layout) | Split your earlier code into three packages with a clean `go.mod` |
| 10 | Files and I/O: `os`, `bufio`, `encoding/json`, `flag`, `time` | Go by Example: Reading Files, JSON, Command-Line Flags, Time | Read and write a JSON file with an atomic save (write temp file, then rename) |
| 11 | Testing: table-driven tests, subtests, `t.Helper`, `t.Cleanup`, coverage, `-race`, benchmarks, fuzzing | Official tutorial: Add a test; Go blog: [Using Subtests and Sub-benchmarks](https://go.dev/blog/subtests) | Tests for everything above, with at least 80% coverage on the packages you own |
| 12-14 | **Project 1: `taskctl`** | Your own notes | Spec is in the Projects section |

Go 1.27 ships `encoding/json/v2` and a standard-library `uuid` package. The old `encoding/json` API still works and is now backed by the v2 implementation. For new code, `uuid.NewV7()` gives you time-sortable IDs, which are a better fit for database keys than purely random ones. You do not need to master either on Day 10; just know they exist.

### When you are stuck

Ask the AI for a drill, not an answer. For Day 3, for example: "Show me five short programs where two slices share a backing array. Ask me for the output of each, one at a time, and explain only after I answer."

### Checkpoint (do not start Phase 2 until all are true)

- You can explain what happens when you `append` to a slice that has spare capacity, and when it does not.
- You can explain why a value-receiver method cannot change its struct.
- You can define a small interface in the package that uses it and fake it in a test.
- You can wrap an error with `%w` and detect the cause with `errors.Is` or `errors.As`.
- Project 1 passes `go vet`, `golangci-lint` and `go test -race ./...`.

## Phase 2: Concurrency, context and net/http (Days 15-24)

This is the week that separates Go developers from people who write Go syntax. You learn goroutines, channels, `context` and the standard-library HTTP server, with no framework yet, so you understand what Echo wraps in the next phase.

| Day | Topic | Learn from | Build from a blank file |
| --- | --- | --- | --- |
| 15 | Goroutines, `sync.WaitGroup` (including `WaitGroup.Go`), data races, the race detector | Tour of Go: Concurrency; [Data Race Detector](https://go.dev/doc/articles/race_detector) | A counter that loses updates with 100 goroutines; find it with `go test -race`, then fix it |
| 16 | Channels: buffered and unbuffered, `close`, `range`, `select`, timeouts | Tour of Go: Concurrency; Go blog: [Pipelines and cancellation](https://go.dev/blog/pipelines) | A three-stage pipeline: generate, square, print |
| 17 | `sync.Mutex`, `RWMutex`, `sync.Once`, `sync/atomic`, `errgroup`, worker pools, goroutine leaks | Go by Example: Worker Pools, Mutexes, Atomic Counters; the `golang.org/x/sync/errgroup` docs | A worker pool that checks 50 URLs with at most 5 in flight |
| 18 | `context`: cancellation, deadlines, `ctx` as the first argument, when not to use `context.Value` | Go blog: [Go Concurrency Patterns: Context](https://go.dev/blog/context) | Add per-request timeouts and Ctrl-C cancellation to Day 17's pool |
| 19 | `net/http` server: `Handler`, `ServeMux` with method and wildcard patterns, JSON in and out, status codes, `http.Server` timeouts, graceful shutdown | Go blog: [Routing Enhancements for Go 1.22](https://go.dev/blog/routing-enhancements); `net/http` docs on pkg.go.dev | A small notes API with `GET /notes/{id}` and `POST /notes`, stored in memory behind a mutex |
| 20 | Middleware as `func(http.Handler) http.Handler`: request ID, logging, panic recovery; testing handlers with `httptest` | `net/http` and `net/http/httptest` docs | Three middlewares chained around Day 19's API, each with a test |
| 21 | The `net/http` client: timeouts, why `http.DefaultClient` is risky, connection reuse | `net/http` docs | Make Day 17's checker use one shared client with a timeout |
| 22-24 | **Project 2: `pulsecheck`** | Your own notes | Spec is in the Projects section |

This phase runs ten days, about a week and a half. Finish Project 2 completely before starting Echo.

### Two Go habits to build now

- Every goroutine you start must have a clear way to stop. Before writing `go func()`, answer "what makes this exit?" Go 1.27 adds a `goroutineleak` profile to `runtime/pprof` that helps find the ones that do not.
- Pass `context.Context` as the first parameter of any function that does I/O, and never store it in a struct.

### When you are stuck

Ask the AI: "Give me a Go program with a subtle data race. Do not tell me where. Let me find it using `go test -race`, then explain the interleaving that causes it."

### Checkpoint

- You can draw, on paper, what happens when a send on an unbuffered channel has no receiver.
- You can write a bounded worker pool from memory, with cancellation.
- You can explain `http.Server` timeouts and perform a graceful shutdown on SIGINT.
- `go test -race ./...` is clean on Project 2.

## Phase 3: Echo v5 and HTTP APIs (Days 25-31)

You now know what `net/http` does. This phase is about what a framework buys you: routing groups, binding, validation, a middleware chain, and one place to turn errors into responses. Echo v5 is small enough that you can still see the `net/http` underneath it.

By the end of the phase you have the in-memory version of `linkbox` running, tested and documented.

| Day | Topic | Learn from | Build from a blank file |
| --- | --- | --- | --- |
| 25 | Why a framework; Echo v5 versus v4; project skeleton; routing; path and query parameters; handler signature | [Echo v5 quick start](https://echo.labstack.com/guide/quickstart/), [`API_CHANGES_V5.md`](https://github.com/labstack/echo/blob/v5/API_CHANGES_V5.md) | `GET /healthz`, `GET /v1/bookmarks`, `GET /v1/bookmarks/{id}` returning JSON |
| 26 | Binding and validation: JSON, path, query, `validator` tags, custom rules, unknown fields | [Echo binding](https://echo.labstack.com/guide/binding/), [`go-playground/validator`](https://github.com/go-playground/validator) | Create and update endpoints that reject bad input with field-level errors |
| 27 | Responses and errors: status codes, `echo.HTTPError`, `HTTPErrorHandler`, RFC 9457 problem details, domain-to-HTTP mapping | [Echo error handling](https://echo.labstack.com/guide/error-handling/), [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) | One error envelope used by every handler, with tests |
| 28 | Middleware: order, RequestID, Recover, RequestLogger with `slog`, CORS, body limit, a small in-memory rate limiter | [Echo middleware](https://echo.labstack.com/middleware/) | Three middlewares plus a per-IP token bucket, each with a test |
| 29 | Testing Echo: `httptest`, `e.NewContext`, table tests, fakes, `testify` | [Echo testing](https://echo.labstack.com/guide/testing/), [`net/http/httptest`](https://pkg.go.dev/net/http/httptest) | Handler and middleware tests with no real network |
| 30 | Config and lifecycle: env config, `http.Server` timeouts, signal handling, `e.Shutdown`, readiness versus liveness | [`net/http` server docs](https://pkg.go.dev/net/http#Server), [Echo graceful shutdown](https://echo.labstack.com/cookbook/graceful-shutdown/) | An app that starts, serves and exits cleanly on SIGINT or SIGTERM |
| 31 | **Project 3, part 1:** in-memory bookmarks API, OpenAPI sketch, README | Your own notes | The full in-memory API, `go test -race`, `golangci-lint` clean |

### Echo v5 survival guide

Most tutorials you find will be v4. When code does not compile, check this list before you doubt yourself:

- Import path is `github.com/labstack/echo/v5`. The module path must include `/v5`.
- Handlers take `*echo.Context`, not `echo.Context`: `func(c *echo.Context) error`.
- `Context` is now a struct. You cannot implement it, and you should not try. Use `echo.ContextGet[T](c, key)` for typed values.
- `e.Logger` is a `*slog.Logger`. There is no custom logger interface to satisfy.
- Request logging is `middleware.RequestLogger()`, not the old `middleware.Logger()`.
- `middleware.Timeout()` was removed from the core. Set `http.Server` timeouts, and use `context.WithTimeout` for per-request work.
- The error handler signature is `func(c *echo.Context, err error)`, with the arguments in that order.
- `echo.NewHTTPError(code, msg)` is non-variadic: two arguments, not a variadic message list.
- Route inspection returns `echo.RouteInfo`, not `*echo.Route`.
- For tracing, use `github.com/labstack/echo-otel/v5`, not the old contrib `otelecho` package.
- Echo v4 receives security and bug fixes only until 2026-12-31. New code should be v5.

A minimal v5 handler looks like this:

```go
func (h *Handler) getBookmark(c *echo.Context) error {
    id := c.Param("id")
    b, err := h.store.Get(c.Request().Context(), id)
    if errors.Is(err, ErrNotFound) {
        return echo.NewHTTPError(http.StatusNotFound, "bookmark not found")
    }
    if err != nil {
        return fmt.Errorf("get bookmark: %w", err)
    }
    return c.JSON(http.StatusOK, b)
}
```

The important part is not the syntax. It is that the handler returns errors instead of writing them, and one error handler decides what the client sees.

### The API rules to build now

- Every handler returns an error or writes exactly one response. Never both.
- Validate at the edge, then trust your own types inside.
- Use a single error shape. Problem details (`type`, `title`, `status`, `detail`, `instance`) is a good default.
- Map domain errors to status codes in one place: `ErrNotFound` to 404, `ErrConflict` to 409, validation to 422 or 400, everything else to 500 with a request ID.
- Never leak database errors, stack traces or internal paths to clients. Log them with the request ID instead.
- Every list endpoint has a limit and a cursor. No unbounded queries.
- Every request has a timeout. A slow client must not hold a connection forever.
- Health endpoints: `/healthz` says the process is alive; `/readyz` says it can serve traffic, which includes a database ping.

### When you are stuck

Ask the AI: "Here is my handler and the JSON it receives. Walk me through the request lifecycle in Echo v5 from `ServeHTTP` to my handler, and point out where binding, validation and the error handler run. Do not rewrite my code."

### Checkpoint

- You can create a new Echo v5 app with two route groups, validation and a custom error handler from a blank file.
- You can explain the order of your middleware and why each one is in that position.
- You can test a handler without starting a real server.
- You can shut the server down gracefully and prove it with a test or a manual SIGTERM.
- Project 3, part 1 passes `go test -race ./...` and `golangci-lint run`.

## Phase 4: PostgreSQL, pgx, migrations and sqlc (Days 32-38)

This is the phase that turns a toy API into a service. You learn SQL properly, use `pgx` directly, manage schema changes with migrations, and generate type-safe query code with `sqlc`. The goal is not to hide SQL behind an ORM; it is to become dangerous with SQL.

| Day | Topic | Learn from | Build from a blank file |
| --- | --- | --- | --- |
| 32 | SQL and Postgres fundamentals: DDL, joins, constraints, indexes, `EXPLAIN ANALYZE`, transactions, isolation, NULL semantics | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html), [Use The Index, Luke](https://use-the-index-luke.com/) | Schema for users, bookmarks and tags; run ten queries in `psql` |
| 33 | pgx v5 and `pgxpool`: connect, ping, pool sizing, timeouts, `Query`, `QueryRow`, `Exec`, scanning, `pgx.ErrNoRows`, `pgconn.PgError` | [pgx README](https://github.com/jackc/pgx), [`pgxpool` docs](https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool) | A repository that reads and writes bookmarks with a real pool |
| 34 | Transactions and concurrency: `pgx.BeginFunc`, isolation, row locks, deadlocks, context cancellation, batch operations | [pgx transactions](https://github.com/jackc/pgx#transactions), [PostgreSQL locking](https://www.postgresql.org/docs/current/explicit-locking.html) | Create a bookmark and its tags atomically; test rollback on failure |
| 35 | Migrations with goose: up and down, `go:embed`, a one-shot migration command, zero-downtime rules, never edit an applied migration | [goose docs](https://github.com/pressly/goose) | Migrations that build the schema from empty; `up`, `down`, `up` |
| 36 | sqlc: config, schema from migrations, queries, generated types, overrides, `sqlc vet`, `WithTx` | [sqlc docs](https://docs.sqlc.dev/), [sqlc with pgx](https://docs.sqlc.dev/en/latest/guides/using-go-and-pgx.html) | Type-safe queries for CRUD, tags, search and keyset pagination |
| 37 | Layering and query quality: handler to service to repository, domain errors, N+1, keyset pagination, indexes, pool math | [Use The Index, Luke](https://use-the-index-luke.com/), [`EXPLAIN` docs](https://www.postgresql.org/docs/current/using-explain.html) | A service layer with no SQL in handlers; plans for the five hottest queries |
| 38 | Wire it into Echo and add integration tests with testcontainers; **Project 3, part 2** | [testcontainers-go](https://golang.testcontainers.org/) | A Postgres-backed API, integration tests, migrations on a clean database |

### The database rules that keep you out of trouble

- **SQL is the source of truth.** Generated Go code is disposable; the schema and queries are not.
- **Migrations are append-only** in any shared environment. Never edit a migration that has run somewhere you cannot reset.
- **Every query has a bound.** No unbounded `SELECT *`, no list endpoint without a limit.
- **Every request has a timeout and every pool has a limit.** A database call without a deadline is an outage waiting for a slow query.
- **Use `timestamptz`, not `timestamp`.** Store UTC and convert at the edge.
- **Choose IDs deliberately.** Identity columns are simple; UUID v7 is sortable and safe to expose. Do not mix the two without a reason.
- **Index for the query you actually run.** Then prove it with `EXPLAIN (ANALYZE, BUFFERS)`. An index that is never used still costs writes.
- **Transactions are short.** Never hold a transaction open across an HTTP call or a slow computation.
- **Map unique violations to a domain error.** A duplicate email is a 409, not a 500. Check `pgconn.PgError.Code == "23505"`.
- **Do not run migrations at application startup with more than one replica.** Use a one-shot job or release command.
- **Back up before destructive changes, and test the restore.** A backup you have never restored is a hope.

### The pgx and sqlc setup that works

`sqlc` can read your goose migration folder directly, so the schema has one source. Point `schema` at the migrations directory, set `sql_package: "pgx/v5"`, and zero-pad migration filenames so lexical order matches numeric order.

```yaml
version: "2"
sql:
  - engine: "postgresql"
    schema: "migrations"
    queries: "queries"
    gen:
      go:
        package: "db"
        out: "internal/db"
        sql_package: "pgx/v5"
        emit_interface: true
        emit_json_tags: true
```

For the pool, set the values explicitly instead of trusting the defaults, especially in a container where the CPU count may be the host's:

```go
cfg, err := pgxpool.ParseConfig(dsn)
if err != nil {
    return nil, fmt.Errorf("parse database url: %w", err)
}
cfg.MaxConns = 10
cfg.MinConns = 1
cfg.MaxConnLifetime = 30 * time.Minute
cfg.MaxConnIdleTime = 5 * time.Minute
cfg.HealthCheckPeriod = 30 * time.Second
cfg.ConnConfig.ConnectTimeout = 5 * time.Second

pool, err := pgxpool.NewWithConfig(ctx, cfg)
if err != nil {
    return nil, fmt.Errorf("create pool: %w", err)
}
if err := pool.Ping(ctx); err != nil {
    pool.Close()
    return nil, fmt.Errorf("ping database: %w", err)
}
```

Pool math is simple and people still get it wrong: `instances × MaxConns` plus migrations plus your `psql` session must stay under Postgres `max_connections`, with room to spare.

### Keyset pagination, not OFFSET

`OFFSET 10000` makes the database walk and throw away 10,000 rows. For a feed, use a cursor:

```sql
-- name: ListBookmarks :many
SELECT id, title, url, created_at
FROM bookmarks
WHERE user_id = $1
  AND deleted_at IS NULL
  AND (created_at, id) < ($2, $3)
ORDER BY created_at DESC, id DESC
LIMIT $4;
```

The index should match: `(user_id, created_at DESC, id DESC)`. Return the last row's `(created_at, id)` as the next cursor. This stays fast at any page depth.

### When you are stuck

Ask the AI: "Here is my table, my query and the `EXPLAIN ANALYZE` output. Explain what Postgres is doing, which index it uses or ignores, and what I should test next. Do not rewrite the query until I ask."

### Checkpoint

- You can take an empty database to the full schema with one command, then roll it back and do it again.
- You can explain the difference between `pgx.ErrNoRows` and a real query error, and handle both.
- You can write a transaction that creates a parent and children atomically.
- You can add a query to sqlc, regenerate, and fix every caller the compiler reports.
- You can show `EXPLAIN ANALYZE` for the list endpoint using an index, not a sequential scan.
- Integration tests start Postgres in a container and pass on a clean machine.

## Phase 5: Testing, slog, config and observability (Days 39-45)

A service you cannot debug at 3 a.m. is not production-grade. This week you make `linkbox` observable and testable: real integration tests, structured logs, validated config, metrics, traces and a load test. None of this is decoration; each piece answers a question you will actually ask.

| Day | Topic | Learn from | Build from a blank file |
| --- | --- | --- | --- |
| 39 | Test strategy: the pyramid, table tests, subtests, `t.Parallel`, `t.Cleanup`, fakes versus mocks, coverage, `-race`, `-shuffle` | [`testing` docs](https://pkg.go.dev/testing), [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests), [testify](https://github.com/stretchr/testify) | Unit tests for the service and handlers; one fake repository |
| 40 | Integration tests: testcontainers-go, Postgres per package, migrations, test isolation, `TestMain`, CI | [testcontainers-go docs](https://golang.testcontainers.org/) | An integration suite that runs with `go test ./...` and no manual database |
| 41 | Structured logging with `slog`: JSON, levels, request-scoped logger, groups, redaction, sampling | [`log/slog` docs](https://pkg.go.dev/log/slog), [Go blog: structured logging](https://go.dev/blog/slog) | Request logging middleware with request ID and redaction tests |
| 42 | Config: env parsing, defaults, validation, fail-fast, secrets, local `.env`, testable config | [12-factor app](https://12factor.net/config), [`os`](https://pkg.go.dev/os) and [`strconv`](https://pkg.go.dev/strconv) docs | `internal/config` with tests for missing and invalid values |
| 43 | Metrics: Prometheus counters, histograms and gauges, `/metrics`, route labels, DB pool, business metrics, cardinality | [Prometheus docs](https://prometheus.io/docs/), [client_golang](https://github.com/prometheus/client_golang) | Metrics middleware plus five useful metrics and example PromQL |
| 44 | Tracing: OpenTelemetry, OTLP, `echo-otel/v5`, `otelpgx`, context propagation, sampling, local Jaeger or Tempo | [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/), [echo-otel](https://github.com/labstack/echo-otel), [otelpgx](https://github.com/exaring/otelpgx) | One trace from HTTP request through the database query, visible locally |
| 45 | Load and profile: k6 scenarios, thresholds, p95 and p99, `pprof` CPU, heap, goroutine and `goroutineleak`, `GOMEMLIMIT`; **Project 3, part 3** | [k6 docs](https://grafana.com/docs/k6/latest/), [Go pprof](https://go.dev/blog/pprof), [goroutine leak profiles](https://go.dev/blog/goroutine-leak-profiles) | A load test with thresholds and a profile of the slowest endpoint |

### The observability rule

Every request should be traceable by one ID across logs, metrics and traces. If a user reports a slow request and you cannot answer "which query, which handler, which dependency, how long", you are missing one of the three.

- **Logs** tell you what happened to one request, in detail. Log at boundaries: request start and end, external calls, state changes, errors. Do not log every line of business logic.
- **Metrics** tell you the shape of traffic over time: request rate, error rate, latency percentiles, pool saturation, queue depth. They are cheap and aggregate; do not put user IDs in labels.
- **Traces** tell you where time went across boundaries. They are the only one of the three that shows the parent-child relationship between an HTTP handler and the SQL query it ran.

### Logging rules that survive review

- Use `slog.NewJSONHandler` in production and a text handler locally. The handler is a dependency; inject it, do not call `slog.Info` from everywhere against the global.
- Put a request ID in the context at the edge. Derive a request-scoped logger with `slog.String("request_id", id)` and pass that logger down.
- Log levels mean something: `Debug` for development, `Info` for lifecycle and state changes, `Warn` for recoverable degradation, `Error` for something a human must look at.
- Never log passwords, tokens, cookies, API keys, full request bodies or full database rows. Redact at the source, not in the log viewer.
- Log the error once, at the boundary that decides what to do with it. Do not log and return at every layer.
- Log the route pattern (`/v1/bookmarks/{id}`), not the raw path. Raw paths create unbounded values.

### Metrics that earn their keep

Start with these five and resist adding twenty:

1. `http_server_requests_total{method,route,status}` as a counter.
2. `http_server_request_duration_seconds{method,route}` as a histogram.
3. `db_pool_connections{state}` as gauges for acquired, idle and total.
4. `db_query_duration_seconds{operation}` as a histogram, if you instrument the repository.
5. One business metric, for example `bookmarks_created_total`.

Use the route pattern as a label. A label containing the bookmark ID will create one time series per row and eventually take down Prometheus.

### Tracing without guesswork

Use `echo-otel/v5` for the HTTP span and `otelpgx` for database spans. Configure the OTLP exporter once in `main`, set a sampler that makes sense for the environment (all requests locally, a small ratio in production), and make sure the request context is passed to every database call. A trace with no child spans usually means someone used `context.Background()` inside the handler.

For local development, run Jaeger all-in-one or the Grafana `otel-lgtm` image in Docker Compose. If the trace is not visible locally, do not move on; the production version will be harder to debug, not easier.

### Load testing is a design review

A k6 script is not about hitting the service as hard as possible. It is about proving a threshold:

```js
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "30s", target: 20 },
    { duration: "1m", target: 50 },
    { duration: "30s", target: 0 },
  ],
  thresholds: {
    http_req_failed: ["rate<0.01"],
    http_req_duration: ["p(95)<300", "p(99)<800"],
  },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/v1/bookmarks?limit=20`);
  check(res, { "status is 200": (r) => r.status === 200 });
  sleep(1);
}
```

When the test fails, do not "fix" it by raising the threshold. Profile the service, look at the pool, the slow query and the alloc profile, change one thing, and run it again.

### When you are stuck

Ask the AI: "Here are my p95 and p99 numbers, the pool stats and the CPU profile from `pprof`. List the three most likely bottlenecks in order, and tell me what measurement would confirm or reject each one. Do not suggest code changes yet."

### Checkpoint

- Unit tests and integration tests are separate, and both run with one command.
- A failing request produces one log line with a request ID, one trace with a database child span, and one metric increment.
- Config fails fast with a clear message when a required variable is missing.
- `go test -race ./...` is clean.
- A k6 run meets its thresholds, and you can explain the slowest endpoint with a profile.
- Project 3 is complete and has a README a stranger could follow.

## Phase 6: Auth, security, Docker, CI and deployment (Days 46-56)

The last phase is about the things that separate "it works on my laptop" from "someone can use it". You add authentication and authorization, harden the API, build a small container, run the stack locally, wire CI, deploy it, and prove it survives load.

The capstone (`relay`) is built alongside these days. The project spec is in the Projects section; the daily topics below apply to it.

| Day | Topic | Learn from | Build from a blank file |
| --- | --- | --- | --- |
| 46 | Password auth: argon2id, salts, constant-time comparison, registration and login, password policy | [OWASP password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [`x/crypto/argon2`](https://pkg.go.dev/golang.org/x/crypto/argon2) | Users table plus register and login endpoints, with tests |
| 47 | Sessions versus JWT: access and refresh tokens, rotation, revocation, `jti`, claims, cookies versus bearer tokens | [`golang-jwt/jwt/v5`](https://github.com/golang-jwt/jwt), [OWASP JWT cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html) | A short-lived access token and a rotating refresh token; logout revokes |
| 48 | Auth middleware and RBAC: the user in context, ownership checks, 401 versus 403, tenant isolation | [Echo middleware](https://echo.labstack.com/middleware/), [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | Protected routes where one user cannot read another user's data |
| 49 | API security: CORS, CSRF, rate limits, body limits, SSRF, SQL injection, security headers, `govulncheck` | [OWASP cheat sheets](https://cheatsheetseries.owasp.org/), [Go vulnerability management](https://go.dev/doc/security/vuln/) | A hardening checklist applied and covered by tests |
| 50 | Docker: multi-stage builds, static binaries, distroless, non-root, `.dockerignore`, image size | [Docker multi-stage](https://docs.docker.com/build/building/multi-stage/), [distroless](https://github.com/GoogleContainerTools/distroless) | An image under about 30 MB that runs as a non-root user |
| 51 | Docker Compose: app, Postgres, migrator, Jaeger, Prometheus and Grafana; healthchecks, seed data, local parity | [Docker Compose docs](https://docs.docker.com/compose/) | `docker compose up` gives a working local stack from a clean checkout |
| 52 | CI: GitHub Actions, lint, tests, race detector, integration tests with a service container, build, `govulncheck`, caching | [GitHub Actions docs](https://docs.github.com/en/actions), [golangci-lint](https://golangci-lint.run/) | A pipeline that is green on every push and pull request |
| 53 | Deploy: Fly.io, Render, Railway or a VPS with Caddy; managed Postgres; secrets; migrations as a release step; rollback | Provider docs, [Caddy docs](https://caddyserver.com/docs/) | A public HTTPS URL serving the API |
| 54 | Production operations: dashboards, alerts, uptime checks, backups and a restore drill, runbook, log retention | [Prometheus docs](https://prometheus.io/docs/), [Grafana docs](https://grafana.com/docs/) | A dashboard, four alerts and a restore you have actually performed |
| 55 | Load test in staging, tune pool and timeouts, fix bottlenecks, check cost; capstone hardening | [k6 docs](https://grafana.com/docs/k6/latest/), [pprof](https://go.dev/blog/pprof) | A load report with before-and-after numbers |
| 56 | Capstone polish: README, architecture diagram, API docs, ADRs, demo, final review | Your own notes | A shipped capstone and a portfolio entry |

### Auth rules that prevent the classic bugs

- **Hash passwords with argon2id or bcrypt, never SHA-256.** Use a per-user salt and a memory-hard configuration. Store the parameters with the hash so you can upgrade later.
- **Compare in constant time.** `subtle.ConstantTimeCompare` for secrets; the password library handles its own comparison.
- **Access tokens are short-lived** (10 to 20 minutes). Refresh tokens are long-lived, rotated on every use, and stored as a hash server-side.
- **Revocation must be possible.** A JWT that cannot be revoked is a session you cannot end. Keep a `jti` denylist or a refresh-token table, and revoke the whole family on reuse.
- **Validate the token, not just decode it.** Check signature, issuer, audience, expiration and the algorithm. Never accept `alg: none`, and never trust the `kid` without a key lookup you control.
- **Cookies are `HttpOnly`, `Secure` and `SameSite`.** If you use cookies for auth, you need CSRF protection. If you use bearer tokens, keep them out of `localStorage` if you can.
- **Authorization is not authentication.** A valid token does not mean the user may read this row. Check ownership or tenant on every query, preferably in SQL, not in a handler `if`.
- **API keys are shown once, stored hashed, and scoped.** Prefix them so support can identify one without seeing the secret.

### The security checklist for the capstone

- Request body limit (`http.MaxBytesReader`) and JSON decoder limits.
- Server read, write and idle timeouts; per-request context deadlines.
- CORS with an explicit allowlist, not `*` on authenticated routes.
- Rate limit per IP and per tenant; return `429` with `Retry-After`.
- SSRF protection for any user-supplied URL: HTTPS only, resolve DNS, block loopback, private, link-local and metadata ranges, re-check after redirects, cap the response size.
- SQL injection is handled by parameterized queries and sqlc; never build SQL with `fmt.Sprintf`.
- No secrets in logs, error messages, metrics labels or traces.
- `govulncheck ./...` in CI, and a dependency update habit.
- Security headers at the proxy or middleware: `X-Content-Type-Options`, `X-Frame-Options` or CSP, `Referrer-Policy`, HSTS at the edge.
- Least privilege for the database user: no superuser, no `CREATE` in production if migrations run as a separate role.

### The Dockerfile that stays small

```dockerfile
FROM golang:1.27 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

Distroless has no shell, so do not put `curl` in a healthcheck. Use the orchestrator's HTTP probe, or add a `healthcheck` subcommand to your own binary.

### CI that catches the things you will miss

A useful pipeline has four jobs, not forty:

1. **Lint and format:** `gofmt -l .`, `go vet ./...`, `golangci-lint run`.
2. **Test:** `go test -race -shuffle=on ./...` with a Postgres service container for integration tests.
3. **Security:** `govulncheck ./...` and a dependency review.
4. **Build:** the Docker image, tagged with the commit SHA, pushed only on `main`.

Add `go mod tidy` and fail if it produces a diff. Add a coverage report, but do not chase 100%; chase tests that fail for the right reason.

### Deployment rules

- Migrations run as a one-shot release step, before the new version serves traffic. They must be backwards-compatible with the previous version so a rollback is possible.
- Secrets come from the platform's secret store, never from the image or the repository.
- Health checks are wired to `/healthz` and `/readyz`; the platform restarts an unhealthy instance.
- Logs go to stdout as JSON; the platform collects them. Do not write log files inside the container.
- Keep the previous image deployable. Know the rollback command before you need it.
- Backups are automatic, but the restore drill is manual. Do it once.

### The production readiness checklist

You can answer yes to all of these before you call the capstone done:

- [ ] Every endpoint has a timeout and a body limit.
- [ ] Every query has a bound and an index that supports it.
- [ ] Every error has a status code, a stable shape and a request ID.
- [ ] Auth is enforced on the server, and ownership is checked in the query.
- [ ] Secrets are hashed or encrypted at rest and absent from logs.
- [ ] Migrations are versioned, reversible where possible, and run as a release step.
- [ ] Logs are structured and redacted; metrics have bounded labels; traces cross the HTTP and DB boundary.
- [ ] There is a dashboard, at least four alerts, and a runbook for the top three failure modes.
- [ ] A backup restore has been performed successfully.
- [ ] A load test meets a written threshold, and you know the first bottleneck.
- [ ] CI runs lint, tests, race, vulnerability scan and build on every change.
- [ ] The README explains how to run it, test it, deploy it and roll it back.

### When you are stuck

Ask the AI: "Act as a skeptical security reviewer. Here is my auth flow and my endpoint list. List the ways an attacker could read another tenant's data, replay a request, or make the server fetch an internal URL. Ask me to prove each mitigation; do not accept 'it is handled'."

### Checkpoint

- You can register, log in, refresh, log out and prove the old refresh token no longer works.
- A second user cannot read or modify the first user's resources, tested at the HTTP layer.
- The image runs as non-root and has no shell.
- `docker compose up` works from a clean clone.
- CI is green, and a red test blocks the merge.
- The capstone is reachable over HTTPS, has a dashboard, and has survived a load test.

## The projects

Four projects carry the roadmap. Each one is small enough to finish and deep enough to expose the next real problem. Build them in order; do not skip Project 2 because it feels like a toy. It is where concurrency stops being a slide deck.

### Project 1: `taskctl` (Days 12-14)

**Goal:** a command-line task manager you would actually keep using. This is where you learn file I/O, JSON, flags, errors, tests and the difference between a script and a tool.

**Commands**

| Command | Behaviour |
| --- | --- |
| `taskctl add "write the README" --due 2026-12-01 --tag docs` | Creates a task, prints its short ID |
| `taskctl list --all --tag docs --sort due` | Lists tasks in a readable table; `--json` for machines |
| `taskctl done <id>` | Marks a task complete, idempotently |
| `taskctl edit <id> --title "..." --due ...` | Updates only the fields provided |
| `taskctl delete <id>` | Deletes one task; asks for confirmation unless `--force` |
| `taskctl export --format json` | Writes the full store to stdout |
| `taskctl stats` | Counts open, done and overdue tasks |

**Requirements**

- Persistent JSON store with an atomic save: write a temp file in the same directory, `fsync`, then `rename`.
- IDs from `uuid.NewV7()` or a short prefix; never reuse an ID.
- Due dates parsed with `time.Parse("2006-01-02", ...)`; overdue is computed in the user's local timezone.
- `--json` output is stable and documented, because scripts will depend on it.
- Exit codes: `0` success, `1` runtime error, `2` usage error. Print errors to stderr, data to stdout.
- No global mutable state. `main` parses flags, calls a `run` function that takes an `io.Writer`, and returns an error.
- Table output uses `text/tabwriter`; do not hand-align with spaces.
- Tests cover the store, the filters and the command parsing. At least one test uses a temporary directory and proves the atomic save.

**Milestones**

- Day 12: `add`, `list`, `done`, in-memory then JSON persistence.
- Day 13: filters, sorting, edit, delete, table and JSON output.
- Day 14: tests, error messages, README, `golangci-lint` clean.

**Stretch (only if the checkpoint is already green)**

- Recurring tasks with a simple `every: daily|weekly` field.
- A SQLite backend behind the same store interface, to feel the cost of persistence choices.
- Shell completion generation with Cobra, if you want to meet the library.

**Acceptance**

- `go test -race ./...` passes.
- Running the binary from a different working directory still finds its config and store, or fails with a clear message.
- Killing the process during a save never leaves a half-written JSON file.

### Project 2: `pulsecheck` (Days 22-24)

**Goal:** a concurrent URL monitor with two faces: a CLI that checks a list of URLs, and a small `net/http` API that stores targets and exposes their check history. This is where goroutines, channels, context and graceful shutdown become muscle memory.

**CLI**

```bash
pulsecheck check --file targets.txt --concurrency 5 --timeout 3s --json
```

- Reads one URL per line, ignores blank lines and comments.
- Runs at most `--concurrency` checks in flight.
- Each check records status code, latency, final URL after redirects, and a short error.
- Cancels everything on Ctrl-C and prints partial results.
- Exits non-zero if any target fails, so it can run in CI.

**API**

| Method | Path | Behaviour |
| --- | --- | --- |
| `POST` | `/targets` | Add a URL with a name |
| `GET` | `/targets` | List targets and their last result |
| `GET` | `/targets/{id}` | One target with recent checks |
| `POST` | `/targets/{id}/check` | Run a check now |
| `GET` | `/checks?target_id=...` | Recent checks, bounded |
| `GET` | `/healthz` | Process is alive |

Store everything in memory behind a `sync.RWMutex` for this project. The point is concurrency, not persistence.

**Requirements**

- Worker pool with a bounded queue; no unbounded `go func()` per URL.
- `context.WithTimeout` per check and a parent context cancelled on shutdown.
- One shared `http.Client` with timeouts and a redirect policy you can explain.
- Middleware for request ID, logging and panic recovery, written as `func(http.Handler) http.Handler`.
- Graceful shutdown on SIGINT and SIGTERM with a deadline.
- `httptest` tests for handlers and middleware; a race-detector test for the worker pool.
- A deliberate leak: write a version that returns early on the first error and leaks sender goroutines, find it with the `goroutineleak` profile, then fix it.

**Milestones**

- Day 22: CLI checker with worker pool, timeout and JSON output.
- Day 23: in-memory store, HTTP API, middleware.
- Day 24: tests, graceful shutdown, profile, README.

**Stretch**

- Server-Sent Events for live check results.
- A scheduler that checks every target every N seconds, with jitter.
- Prometheus metrics for check duration and failures.

**Acceptance**

- `go test -race ./...` is clean.
- Ctrl-C during a run stops new checks and waits for in-flight ones, or returns after the shutdown deadline.
- The API never spawns more than the configured number of concurrent checks.
- You can show the leak profile before and after the fix.

### Project 3: `linkbox` (Days 31, 38, 45)

**Goal:** a bookmarks API that grows in three stages: in-memory on Echo, then Postgres with pgx and sqlc, then tested and observable. This is the project you will show in interviews because it demonstrates the whole stack without being a tutorial clone.

**Data model**

```text
users(id, email, password_hash, created_at)
bookmarks(id, user_id, url, title, notes, visibility, version, created_at, updated_at, deleted_at)
tags(id, user_id, name, created_at)
bookmark_tags(bookmark_id, tag_id)
```

Constraints that matter:

- `users.email` is unique and case-insensitive (store lowercase, or use `citext`).
- `bookmarks.url` has a length check; `title` has a length check.
- `bookmarks.version` increments on every update for optimistic concurrency.
- `deleted_at` is soft delete; every read filters it out.
- `bookmark_tags` has a composite primary key and cascades on delete.
- A generated `tsvector` column plus a GIN index for search, if you do full-text search.

**Endpoints**

| Method | Path | Notes |
| --- | --- | --- |
| `POST` | `/v1/auth/register` | Email and password; returns a user, never the hash |
| `POST` | `/v1/auth/login` | Returns access and refresh tokens |
| `POST` | `/v1/auth/refresh` | Rotates the refresh token |
| `POST` | `/v1/auth/logout` | Revokes the refresh token family |
| `GET` | `/v1/bookmarks` | `limit`, `cursor`, `tag`, `q`, `visibility` |
| `POST` | `/v1/bookmarks` | Validates URL and title; supports `Idempotency-Key` |
| `GET` | `/v1/bookmarks/{id}` | 404 for another user's bookmark, not 403 |
| `PATCH` | `/v1/bookmarks/{id}` | Requires `If-Match` or a `version` field |
| `DELETE` | `/v1/bookmarks/{id}` | Soft delete; idempotent |
| `POST` | `/v1/bookmarks/{id}/archive` | Sets visibility to archived |
| `GET` | `/v1/tags` | Tags with bookmark counts |
| `GET` | `/healthz`, `/readyz`, `/metrics` | Operations |

The auth endpoints arrive in Phase 6. Until then, use a fixed development user so the ownership checks still have a shape.

**Part 1 (Day 31): in-memory**

- Echo v5 app with route groups, binding, validation and one error envelope.
- In-memory repository behind an interface; no database yet.
- Request ID, recovery, request logging, body limit, CORS.
- Graceful shutdown.
- Handler tests with `httptest`.
- An OpenAPI sketch in `openapi.yaml`; it does not need to be complete, but it must match the routes you built.

**Part 2 (Day 38): Postgres**

- goose migrations from empty to the full schema.
- sqlc queries for every endpoint, including keyset pagination and search.
- `pgxpool` configured explicitly, pinged at startup, closed on shutdown.
- Service layer that maps `pgx.ErrNoRows` and unique violations to domain errors.
- Create bookmark plus tags in one transaction.
- Integration tests with testcontainers-go.
- `EXPLAIN ANALYZE` for the list query; add the index it needs.

**Part 3 (Day 45): production shape**

- `slog` with request-scoped loggers and redaction tests.
- Prometheus metrics with route labels and pool gauges.
- OpenTelemetry trace from HTTP through pgx, visible in Jaeger locally.
- k6 load test with thresholds; one profile of the slowest endpoint.
- README with architecture, data model, run instructions and tradeoffs.

Docker, Compose and CI are added in Phase 6. If time is tight, containerize the capstone first; the same Dockerfile pattern applies to `linkbox` later.

**Acceptance**

- A new developer can clone, `docker compose up`, run migrations, and hit the API with the README alone.
- One user cannot read, update or delete another user's bookmark; there is an HTTP test for each.
- Duplicate create with the same idempotency key returns the original response, not a second row.
- Patching with a stale version returns 409, not a lost update.
- The list endpoint stays under the k6 p95 threshold at the target load.
- Migrations run from empty, down, and up again without manual steps.

**Stretch**

- Full-text search with `websearch_to_tsquery` and highlighted snippets.
- ETag and `If-None-Match` for GET responses.
- A small HTML front end with `templ` or `html/template` to feel server-rendered Go.
- An outbox table that emits a `bookmark.created` event for the capstone to consume.

### Project 4 (capstone): `relay` (Days 46-56)

**Goal:** a multi-tenant webhook delivery service. It is the best capstone for this roadmap because it forces you through the hard parts of backend work: idempotency, background jobs, retries, signing, SSRF, rate limits, tenant isolation, observability and operations. It is also a real product people pay for, so the design decisions are not artificial.

**The problem**

A tenant registers an endpoint and subscribes to event types. The tenant sends an event to your API. You store it, fan it out to every matching endpoint, and deliver it over HTTP with a signature. Delivery is at-least-once, so receivers can deduplicate by event ID. Failures retry with backoff and eventually land in a dead-letter state that a human can replay.

**Minimum viable feature set**

| Area | Requirement |
| --- | --- |
| Tenants | Create a tenant; every row and query is scoped by `tenant_id` |
| API keys | Create, list, revoke; show the secret once; store only a hash and a prefix |
| Endpoints | Create, list, disable; URL, description, subscribed event types, generated signing secret |
| Events | `POST /v1/events` with `Idempotency-Key`; store the event and fan out |
| Deliveries | One row per event-endpoint pair; status, attempts, next attempt, last error |
| Worker | Claim due deliveries with `FOR UPDATE SKIP LOCKED` or River; deliver with a timeout |
| Signing | HMAC-SHA256 over `timestamp + "." + raw_body`; send event ID, timestamp and signature headers |
| Retries | Exponential backoff with jitter; respect `Retry-After`; max attempts; dead-letter |
| Replay | Requeue a dead-letter delivery by ID; never duplicate the event |
| Observability | Metrics, traces, structured logs, `/healthz`, `/readyz`, `/metrics` |
| Security | SSRF protection, body limits, per-tenant rate limits, HTTPS only, no redirects or validated redirects |

**Data model**

```text
tenants(id, name, created_at)
api_keys(id, tenant_id, prefix, key_hash, last_used_at, revoked_at, created_at)
endpoints(id, tenant_id, url, description, event_types text[], secret_encrypted, active, created_at)
events(id, tenant_id, type, payload jsonb, idempotency_key, created_at)
deliveries(id, tenant_id, event_id, endpoint_id, status, attempts, next_attempt_at, last_error, created_at, updated_at)
delivery_attempts(id, delivery_id, attempt, status_code, latency_ms, error, created_at)
```

Constraints and indexes:

- Unique `(tenant_id, idempotency_key)` on `events`.
- Unique `(event_id, endpoint_id)` on `deliveries`.
- Index `deliveries(status, next_attempt_at)` for the worker claim.
- Index `deliveries(tenant_id, created_at DESC)` for the dashboard.
- `event_types` can be a `text[]` with a GIN index, or a join table if you prefer normalization.
- API keys: store `sha256(secret)` and a short prefix. The raw key is never recoverable.
- Endpoint signing secrets: encrypt at rest if you can; at minimum, do not log them and do not return them after creation.

**Delivery contract**

Request headers:

```text
Relay-Event-Id: 0193...
Relay-Event-Type: bookmark.created
Relay-Delivery-Id: 0193...
Relay-Timestamp: 1790000000
Relay-Signature: v1=<hex hmac-sha256(secret, timestamp + "." + raw_body)>
User-Agent: relay/1.0
Content-Type: application/json
```

- Success: any `2xx`.
- Permanent failure: `410 Gone` disables the endpoint; other `4xx` (except `408` and `429`) dead-letters the delivery.
- Retry: `408`, `429`, `5xx`, network error and timeout.
- Timeout: 10 seconds per attempt; read at most 64 KB of the response body for the log.
- Backoff: 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 24 hours, with jitter. Max 8 attempts.
- Idempotency: the receiver deduplicates on `Relay-Event-Id`. Document this in the README.

**SSRF protection is not optional**

A webhook service is an SSRF machine if you let it fetch any URL. Before every request:

1. Parse the URL; require `https`.
2. Resolve the hostname yourself.
3. Reject loopback, private, link-local, multicast, unspecified and cloud metadata ranges (`169.254.169.254`, `fd00::/8`, and the rest).
4. Connect to the resolved IP, not a second DNS lookup, or re-check after resolution.
5. Disable redirects, or validate every hop with the same rules.
6. Cap the response body and the total time.
7. Log the rejection with the tenant and endpoint, without leaking the secret.

Write table-driven tests for the IP ranges. This is security code; a missed range is a real vulnerability.

**Worker design**

Start with Postgres, not Redis. The job and the data it refers to live in the same transaction, so a rolled-back event never produces a delivery. Use `SELECT ... FOR UPDATE SKIP LOCKED` with a small batch:

```sql
-- name: ClaimDueDeliveries :many
UPDATE deliveries
SET status = 'processing', updated_at = now()
WHERE id IN (
  SELECT id FROM deliveries
  WHERE status = 'pending' AND next_attempt_at <= now()
  ORDER BY next_attempt_at
  FOR UPDATE SKIP LOCKED
  LIMIT $1
)
RETURNING *;
```

If you want the production-ready version, use [River](https://riverqueue.com/docs), which gives you transactional enqueue, retries, a UI and metrics without writing the claim loop yourself. Either way, the concepts are the same; do not use an in-memory channel as the only queue.

**Milestones**

- Days 46-47: schema, tenants, API keys, endpoints, auth middleware.
- Days 48-49: event ingest, idempotency, fan-out, delivery rows.
- Day 50: worker, HTTP delivery, signing, timeout.
- Day 51: retry schedule, dead-letter, replay.
- Day 52: SSRF, rate limits, body limits, tests.
- Day 53: Docker, compose, CI.
- Day 54: deploy, migrations as a release step.
- Day 55: metrics, traces, dashboard, alerts, load test.
- Day 56: README, architecture diagram, demo, final review.

**Tests that prove it works**

- Signature golden test: a known secret, timestamp and body produce a known signature.
- Idempotency: the same key twice returns the same event and creates no duplicate deliveries.
- Retry schedule: fake clock, assert the exact next attempt times.
- Permanent versus retryable status codes.
- SSRF table: private IPs, metadata IP, redirect to private IP, non-HTTPS.
- Tenant isolation: tenant A cannot read tenant B's events, endpoints or deliveries.
- Integration: Postgres in a container, worker processes a due delivery against a test server.
- Load: 50 events per second, p95 ingest latency under a threshold, no queue growth.

**Stretch**

- River UI or a small admin dashboard for deliveries.
- OpenAPI spec and a generated Go client.
- Terraform for the deployed infrastructure.
- Kubernetes manifests with a worker deployment and an HPA.
- A second delivery transport (SQS or NATS) behind the same interface, to compare tradeoffs.

### Alternate capstones

If `relay` does not appeal to you, pick one of these. The requirements are the same shape: auth, Postgres, background work, observability, deployment.

- **`ledger`**: invoices and payments with a double-entry ledger. The hard part is correctness: idempotent payment webhooks, immutable entries, reconciliation, and a report that sums to zero.
- **`pulse`**: a status-monitor SaaS. The hard part is scheduling: checks every minute, incident state machines, notifications, and a public status page that stays up when the main app is down.
- **`shortly`**: a URL shortener with click analytics. The hard part is read scaling: Redis caching, rate limits, redirect latency, and aggregation without slowing the redirect path.

Do not pick all three. One capstone finished beats three started.

## How to use AI as a tutor (not a crutch)

AI is the best free tutor you have ever had, and the fastest way to learn nothing. The difference is the contract you set before the first prompt.

### The contract

1. **The AI does not write your solution.** It explains, quizzes, reviews and gives hints. You type the code.
2. **Ask for a hint ladder, not an answer.** "Hint 1: which package should I read? Hint 2: what does the error mean? Hint 3: show me the smallest failing example, not my code."
3. **Make it cite the official docs.** If it cannot point to a page, treat the answer as a hypothesis.
4. **Ask it to quiz you after every topic.** Recognition is not recall. If you cannot answer without notes, you do not know it.
5. **Never paste code you cannot explain line by line.** This is the rule that separates learning from collecting.
6. **Use it to review your diff, not to create the diff.** The review is where the learning compounds.

### Prompts you will reuse

**Daily lesson**

```text
You are my Go tutor for Day {N} of an 8-week backend roadmap. Topic: {topic}.

Rules:
- Do not write the solution to my project.
- Teach in small steps. Ask me to predict the output before you reveal it.
- Cite the official Go or package documentation I should read.
- End with one exercise I must type from a blank file and one quiz question.

Start by asking what I already know about {topic}.
```

**Quiz me**

```text
Quiz me on {topic}. Ten questions, one at a time. Wait for my answer before the next.
After each answer: say correct or incorrect, explain why in two sentences, and name the exact doc section I should reread.
No code unless I ask for it.
```

**Code review**

```text
Review this Go code as a senior backend reviewer. Focus on correctness, error handling, context, concurrency, SQL, security and tests.
Do not rewrite it. List findings by severity with file:line and a one-sentence fix.
Then ask me to fix the top three myself.

{code}
```

**Debug hint ladder**

```text
I am stuck on this error: {error}

Do not give me the answer. Ask for the smallest reproduction, then give hints one at a time.
After I fix it, explain the root cause and the general rule I should remember.
```

**Explain an error**

```text
Explain this Go error in plain English. Then show the smallest standalone program that reproduces it, then the fix.
Do not use my project code.

{error}
```

**Design review**

```text
Here is my design for {feature}: {design}

Ask me ten questions a senior engineer would ask about correctness, failure modes, data consistency, security, observability and cost.
Do not approve the design until I answer them.
```

**Incident simulation**

```text
Simulate a production incident for my service: {service}.
Give me symptoms only, one update at a time: logs, metrics, user reports.
I will ask for dashboards and run commands. Do not reveal the root cause until I write a postmortem.
```

**Interview practice**

```text
Act as a Go backend interviewer. Run a 45-minute system design interview for {problem}.
Ask one question at a time, challenge my tradeoffs, and score me at the end on correctness, depth and communication.
```

**Compare tools**

```text
Compare {A} and {B} for {use case}.
Give a table of the model, guarantees, failure modes, operational cost and when to choose each.
Then quiz me with five questions that require applying the comparison.
```

**Checkpoint examiner**

```text
Examine me on the Phase {N} checkpoint. Ask each item as a practical task or question, one at a time.
I must answer without notes. Mark pass or fail and tell me exactly what to repeat.
```

**Refactor challenge**

```text
Here is working code: {code}

Give me a refactor challenge that removes duplication without adding a framework.
Constraints: keep behavior, keep tests green, no new dependencies.
Review my diff when I am done.
```

**Read the docs with me**

```text
I am reading {URL}.
Summarize the ten most important points for a backend developer, then ask me five questions that require applying them, not reciting them.
```

**Explain at three levels**

```text
Explain {concept} at three levels: junior, mid and senior.
Then give one production failure caused by misunderstanding it.
```

## Free resources

Everything below is free to read. No books, no paid course, no "part two on my website" trap. When a link goes stale, search the exact title plus `go.dev` or `pkg.go.dev`; the official page is usually the first result.

### Official Go

- [The Go documentation](https://go.dev/doc/) — the root of everything.
- [A Tour of Go](https://go.dev/tour/) — the fastest way to see the language.
- [Go by Example](https://gobyexample.com/) — one runnable page per concept.
- [The Go Blog](https://go.dev/blog/) — the articles that explain why, not just how.
- [Effective Go](https://go.dev/doc/effective_go) — style and idioms; read it after you can write small programs.
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) — the checklist senior reviewers use.
- [Organizing a Go module](https://go.dev/doc/modules/layout) — project layout without cargo culting.
- [Go 1.27 release notes](https://go.dev/doc/go1.27) — generic methods, `encoding/json/v2`, `uuid`, `goroutineleak`.
- [Goroutine Leak Profiles](https://go.dev/blog/goroutine-leak-profiles) — the Go 1.27 debugging article.
- [Go vulnerability management](https://go.dev/doc/security/vuln/) — `govulncheck` and the database behind it.
- [Go security policy](https://go.dev/doc/security/) — how the team handles vulnerabilities.

### HTTP and APIs

- [`net/http` documentation](https://pkg.go.dev/net/http) — read the `Server`, `Client` and `ServeMux` sections properly.
- [Routing enhancements in Go 1.22](https://go.dev/blog/routing-enhancements) — method and wildcard patterns.
- [Echo v5 documentation](https://echo.labstack.com/docs) — quick start, binding, middleware, error handling, testing.
- [Echo v4 to v5 API changes](https://github.com/labstack/echo/blob/v5/API_CHANGES_V5.md) — the file that saves you from broken tutorials.
- [`go-playground/validator`](https://github.com/go-playground/validator) — struct tags and custom validations.
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) — a standard error shape.
- [OpenAPI 3.1 specification](https://spec.openapis.org/oas/latest.html) — the contract format.
- [`oapi-codegen`](https://github.com/oapi-codegen/oapi-codegen) — generate Go types and clients from OpenAPI.

### Databases

- [PostgreSQL documentation](https://www.postgresql.org/docs/current/) — the tutorial, then the SQL reference.
- [Use The Index, Luke](https://use-the-index-luke.com/) — the best free explanation of index design.
- [PG Exercises](https://www.pgexercises.com/) — practice SQL against a real schema.
- [pgx](https://github.com/jackc/pgx) — the driver, the pool and the tracer interfaces.
- [`pgxpool` documentation](https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool) — pool configuration and stats.
- [sqlc documentation](https://docs.sqlc.dev/) — config, queries, migrations and generated code.
- [sqlc with pgx](https://docs.sqlc.dev/en/latest/guides/using-go-and-pgx.html) — the exact integration you need.
- [goose](https://github.com/pressly/goose) — migrations, embedding and providers.
- [River](https://riverqueue.com/docs) — transactional background jobs in Postgres.
- [Atlas](https://atlasgo.io/docs) — an alternative migration tool; know it exists, do not add it to the capstone.

### Testing

- [`testing` documentation](https://pkg.go.dev/testing) — subtests, cleanup, fuzzing, benchmarks.
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) — free, test-first, and it grows with you.
- [`testify`](https://github.com/stretchr/testify) — `require` and `assert`, used sparingly.
- [testcontainers-go](https://golang.testcontainers.org/) — real Postgres, Redis and friends in tests.
- [`goleak`](https://github.com/uber-go/goleak) — catch leaked goroutines in tests.
- [`testing/synctest`](https://pkg.go.dev/testing/synctest) — deterministic concurrency tests in modern Go.

### Observability

- [`log/slog` documentation](https://pkg.go.dev/log/slog) — handlers, levels, groups, attributes.
- [Structured logging with slog](https://go.dev/blog/slog) — the design rationale.
- [Prometheus documentation](https://prometheus.io/docs/) — concepts, PromQL, instrumentation.
- [`client_golang`](https://github.com/prometheus/client_golang) — counters, histograms, gauges and the handler.
- [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/) — SDK, exporters, propagation.
- [echo-otel](https://github.com/labstack/echo-otel) — the official Echo v5 middleware.
- [otelpgx](https://github.com/exaring/otelpgx) — database spans and pool metrics.
- [k6 documentation](https://grafana.com/docs/k6/latest/) — scenarios, checks and thresholds.
- [Profiling Go programs](https://go.dev/blog/pprof) — CPU, heap and goroutine profiles.

### Security

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — password storage, JWT, authorization, SSRF, CSRF.
- [OWASP Top Ten](https://owasp.org/www-project-top-ten/) — the failure modes to design against.
- [`golang-jwt/jwt/v5`](https://github.com/golang-jwt/jwt) — signing, parsing and validation options.
- [`x/crypto/argon2`](https://pkg.go.dev/golang.org/x/crypto/argon2) — the password hashing primitive.
- [`govulncheck`](https://go.dev/doc/security/vuln/) — run it before every deploy.
- [Go security best practices](https://go.dev/doc/security/best-practices) — the short official list.

### Shipping

- [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — the pattern in the Dockerfile above.
- [Distroless images](https://github.com/GoogleContainerTools/distroless) — small, no shell, non-root.
- [Docker Compose](https://docs.docker.com/compose/) — local parity without a cluster.
- [GitHub Actions](https://docs.github.com/en/actions) — workflows, services, caching, secrets.
- [golangci-lint](https://golangci-lint.run/) — installation, configuration and CI.
- [Caddy](https://caddyserver.com/docs/) — automatic HTTPS on a VPS.
- [Fly.io docs](https://fly.io/docs/), [Render docs](https://render.com/docs), [Railway docs](https://docs.railway.com/) — three ways to get a public URL.

### Practice and community

- [Exercism Go track](https://exercism.org/tracks/go) — small exercises with mentored feedback.
- [Gophercises](https://gophercises.com/) — free project-based exercises.
- [Awesome Go](https://github.com/avelino/awesome-go) — the map of the ecosystem; use it to look things up, not to collect dependencies.
- [roadmap.sh backend](https://roadmap.sh/backend) — a visual map of the wider backend world.
- [Go Time podcast](https://changelog.com/gotime) — free episodes on design and operations.
- [GopherCon talks on YouTube](https://www.youtube.com/@GopherAcademy) — conference depth, free. Check the year and the Go version before copying code.

### A note on video

Video is the slowest way to learn a reference language because you cannot search it. Use it for intuition: a talk on the scheduler, a live debugging session, a design discussion. Skip any tutorial that teaches Echo v4 without saying so, uses `http.DefaultClient` without a timeout, or hides the second half behind a paywall. The official docs and a real project will take you further in the same hour.

## After the 8 weeks: where to go next

Eight weeks gives you the trunk. Now pick one branch and go deep for 30 to 90 days. Do not start four at once.

| Track | Why it matters | First thing to build | Start with |
| --- | --- | --- | --- |
| gRPC and Connect | Typed service-to-service calls, streaming, schema evolution | Convert `linkbox`'s internal API to Connect, keep HTTP as the edge | [Connect docs](https://connectrpc.com/docs/go/getting-started), [Buf](https://buf.build/docs/) |
| Messaging and events | Decouple services, handle fan-out, build an outbox | Publish `bookmark.created` to NATS JetStream; add an idempotent consumer | [NATS docs](https://docs.nats.io/), [JetStream](https://docs.nats.io/nats-concepts/jetstream) |
| Redis and caching | Read scaling, rate limits, ephemeral state | Cache the redirect path in `shortly`; measure hit rate and stampede behaviour | [`go-redis`](https://github.com/redis/go-redis), [Redis docs](https://redis.io/docs/latest/) |
| Advanced Postgres | The database is usually the bottleneck and the source of truth | Partition a large table, add `pg_stat_statements`, run a vacuum and bloat review | [Postgres docs](https://www.postgresql.org/docs/current/), [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) |
| Kubernetes and Terraform | Operate more than one service without snowflakes | Deploy `relay` with a worker Deployment, HPA and managed Postgres | [Kubernetes docs](https://kubernetes.io/docs/), [Terraform docs](https://developer.hashicorp.com/terraform/docs) |
| Distributed systems | Consistency, idempotency, retries, sagas, backpressure | Build the outbox pattern and a consumer that survives duplicates | [MIT 6.824 lectures](https://pdos.csail.mit.edu/6.824/) |
| WebSockets and SSE | Real-time updates without polling | Live delivery status in `relay` over SSE, then WebSockets | [`nhooyr/websocket`](https://github.com/coder/websocket), [`net/http` flusher](https://pkg.go.dev/net/http#Flusher) |
| Server-rendered UI | Many Go products are HTML, not JSON | Add a `templ` dashboard to `relay` | [`templ`](https://templ.guide/), [`html/template`](https://pkg.go.dev/html/template) |
| CLI and tooling | Internal tools are how you multiply a team | Turn `taskctl` into a Cobra app with completion and config | [Cobra](https://cobra.dev/) |
| Security and identity | OAuth2, OIDC, WebAuthn, mTLS | Add OIDC login to `relay` with a real identity provider | [OIDC spec](https://openid.net/specs/openid-connect-core-1_0.html), [ORY Hydra](https://www.ory.sh/hydra/) |
| Performance and runtime | Fewer machines, lower latency, fewer surprises | Write a benchmark, read the escape analysis, tune `GOGC` and `GOMEMLIMIT` | [Go runtime docs](https://pkg.go.dev/runtime), [pprof](https://go.dev/blog/pprof) |
| Open source | Reading and changing real code is the next level | Fix one issue in a library you already use | [Go project contributing guide](https://go.dev/doc/contribute) |

### A 90-day continuation plan

- **Days 1-30:** pick gRPC/Connect. Convert one internal boundary in `linkbox` or `relay`. Learn protobuf, `buf generate`, interceptors, deadlines and error codes. Ship it with tests.
- **Days 31-60:** add messaging. Publish domain events to NATS JetStream or Kafka. Implement the transactional outbox, an idempotent consumer, retries and a dead-letter queue. Measure end-to-end lag.
- **Days 61-90:** operate it. Deploy to Kubernetes or a small VPS cluster with Terraform, add dashboards and alerts, run a game day, write a postmortem. The goal is one incident you caused and fixed.

If you only have 30 days, do the first track and stop. Depth beats a long list.

## Common mistakes to avoid

1. **Tutorial hopping.** One project finished beats ten courses started. The roadmap is the constraint.
2. **Copy-pasting AI code.** You will pass the test and fail the interview. Type it, then explain it out loud.
3. **Learning a framework before `net/http`.** You will not know what the framework is doing or where to look when it breaks.
4. **Using an ORM before you can write a join.** SQL is the skill; the ORM is a convenience.
5. **Goroutines without a stop condition.** Every `go func()` needs an answer to "what makes this exit?"
6. **Ignoring `context`.** A request without a deadline is a resource leak with extra steps.
7. **No timeouts anywhere.** Server, client, database, background job. Pick a number and justify it.
8. **Unbounded queues and worker pools.** Memory is not a queue; it is a future outage.
9. **`http.DefaultClient`.** It has no timeout and is shared globally. Build your own.
10. **Logging secrets.** Passwords, tokens, cookies and full bodies do not belong in logs, even at debug level.
11. **Returning 500 for validation errors.** A bad request is not a server bug. Map errors deliberately.
12. **Running migrations at startup with multiple replicas.** Use a one-shot release step.
13. **No idempotency.** Retries are inevitable; duplicate writes should not be.
14. **Testing only the happy path.** The bugs live in the nil, the duplicate, the timeout and the cancelled context.
15. **Over-abstraction.** A new interface for every function is not architecture; it is indirection. Add the seam when you have a second implementation or a test that needs it.
16. **No README.** A project nobody can run is a screenshot, not a portfolio piece.

## Final checklist

Use this as the definition of done for the whole roadmap.

**Language and HTTP**

- [ ] I can build a small Go program from a blank file without a tutorial.
- [ ] I can explain slices, maps, interfaces, errors and generics with examples.
- [ ] I can write a `net/http` server with routing, middleware and graceful shutdown.
- [ ] I can explain the Echo v5 handler signature and the v4 differences.

**Database**

- [ ] I can design a normalized schema with the right constraints and indexes.
- [ ] I can write joins, transactions and keyset pagination without an ORM.
- [ ] I can take an empty database to the current schema with migrations.
- [ ] I can add a sqlc query, regenerate and fix the callers.
- [ ] I can read `EXPLAIN ANALYZE` and tell an index scan from a sequential scan.

**Testing and quality**

- [ ] I have unit tests, integration tests and at least one load test.
- [ ] `go test -race ./...`, `go vet ./...` and `golangci-lint run` are clean.
- [ ] I can write a failing test first and make it pass.
- [ ] I can debug a goroutine leak with the `goroutineleak` profile.

**Observability**

- [ ] Every request has a request ID that appears in logs and traces.
- [ ] I have metrics for rate, errors, latency and saturation.
- [ ] I can find a slow request in a trace and name the query that caused it.
- [ ] I have a dashboard and four alerts that would actually wake someone.

**Security**

- [ ] Passwords are hashed with argon2id or bcrypt.
- [ ] Access tokens are short-lived; refresh tokens rotate and can be revoked.
- [ ] Authorization is checked on the server, in the query, not just in the UI.
- [ ] I have SSRF, CORS, CSRF, rate limit and body limit protections where they apply.
- [ ] `govulncheck ./...` is clean and runs in CI.

**Shipping**

- [ ] The image is small, runs as non-root and has no shell.
- [ ] `docker compose up` works from a clean clone.
- [ ] CI runs lint, tests, race, vulnerability scan and build.
- [ ] The service is deployed over HTTPS with a managed database.
- [ ] Migrations run as a release step and are backwards-compatible.
- [ ] I have restored a backup and know the rollback command.
- [ ] The README explains run, test, deploy and rollback.

**Portfolio**

- [ ] Four repos with meaningful commit history.
- [ ] Each README has a problem statement, architecture, tradeoffs and a demo.
- [ ] The capstone has a public URL and a short demo video or GIF.
- [ ] I can explain every line of the capstone without notes.

## Appendix: commands you will retype

**Go**

```bash
go mod init example.com/app
go get ./...
go mod tidy
go run .
go build ./...
go test ./... -race -shuffle=on
go test ./... -coverprofile=cover.out
go tool cover -html=cover.out
go vet ./...
golangci-lint run
govulncheck ./...
go tool pprof -http=:8081 cpu.prof
```

**Docker**

```bash
docker build -t app .
docker run --rm -p 8080:8080 --env-file .env app
docker compose up --build
docker compose down -v
docker compose logs -f api
```

**Postgres**

```bash
docker run --rm -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=app \
  postgres:18

psql "postgres://postgres:postgres@localhost:5432/app?sslmode=disable"
```

**sqlc and goose**

```bash
sqlc generate
goose -dir migrations postgres "$DATABASE_URL" up
goose -dir migrations postgres "$DATABASE_URL" down
goose -dir migrations postgres "$DATABASE_URL" status
```

**Load testing**

```bash
k6 run loadtest.js
BASE_URL=http://localhost:8080 k6 run loadtest.js
```

**Git**

```bash
git switch -c day-25-echo
git add -A
git commit -m "day 25: echo routing and health check"
git push -u origin day-25-echo
```

---

If you follow the days, finish the checkpoints and ship the four projects, you will not be "someone who did a Go course". You will be someone who has built, tested, secured, deployed and debugged a Go service. That is the difference that matters.
