# project-structure

A ten-go business service is split into layers, and every layer depends only on the ones below it:

**entry → config → core services → route assembly → handler → logic → model**

HTTP details stay in `handler`, business rules stay in `logic`, infrastructure stays in `svc`, and persistence stays in `model`/`db`, so each layer can change without rewriting the others.

## Decide the shape first

Ask the user before generating a skeleton: is this a **monolithic application** with one business domain, or a **modular monolith** whose one binary serves several business domains (admin, user, common, …)?

| Shape | Use when | Layout |
|-------|----------|--------|
| Monolithic application | one business domain, one client type | Monolithic layout below |
| Modular monolith | admin + user + common, or several client types sharing one backend | Modular monolith layout below, modeled on `ten-admin` |

Both shapes follow the same rules: `svc.ServiceContext` holds core infrastructure only, `route` assembles Logic and Handler, and dependencies point one way. If the user has no preference, default to a monolithic application.

## Layering at a glance

```txt
main.go
 ├─ config.Config          conf: file + env + defaults + validation
 ├─ svc.ServiceContext     core infrastructure: orm / redisx / token / storage
 ├─ route.Register         builds Logic + Handler, then registers routes
 └─ service.ServiceGroup   rest.Server + trace agent + background services

handler ──► logic ──► model
   │           └────► logic/store ──► orm / redisx
   └──► rest: Bind / OkJSONCtx / ErrorJSONCtx
```

Rules:

1. **One-way dependencies**: `handler → logic → model`. A lower layer never imports a higher one, and `model` imports no business package.
2. **`handler` is thin**: bind → call one Logic method → write the response. No SQL and no business branching.
3. **`logic` owns the rules**: transactions, invariants, cross-model orchestration and cache usage. Pure storage calls belong in `logic/store/`.
4. **`middleware` sits beside `handler`**: both are mounted by `route`, but middleware depends only on `svc`/core and must not import `handler` or `logic`.
5. **`config` is shared, `svc` builds core**: `config` only declares settings; `svc` creates and owns core components (DB, Redis, token parser, storage, limiters). It does **not** create Logic or Handler.
6. **`route` assembles business objects**: it builds each Logic from `*svc.ServiceContext`, wraps it in a Handler and registers the routes. `svc` therefore stays stable as business modules grow.
7. **`main.go` only wires**: load config → build the ServiceContext → register routes → start the service group.

## Monolithic application layout

```txt
my-service/
├── main.go                 # Entry: load config → create ServiceContext → register routes → start service group
├── config/                 # Config definitions (struct + json tag defaults/validation, loaded with conf)
│   └── config.go
├── svc/                    # Core infrastructure: ServiceContext (no Logic/Handler)
│   └── context.go
├── route/                  # Assembly + routing: builds Logic/Handler, registers all routes
│   └── route.go
├── middleware/             # Middleware layer: auth, audit, permissions, context injection, etc.
│   ├── auth.go
│   ├── audit.go
│   └── context.go
├── handler/                # Handler layer: bind params + call Logic + unified response (thin layer)
│   ├── account.go
│   └── order.go
├── logic/                  # Business logic layer: core business, transactions, rules
│   ├── account.go
│   ├── order.go
│   └── store/              # Optional: storage interfaces and implementations (e.g. KVStore db/redis backends)
├── model/                  # Data model layer: GORM entities, constants, DTOs
│   ├── account.go
│   └── order.go
├── db/                     # Database layer: migrations + seed data
│   └── migrate.go
├── docs/                   # Design documents
├── config.yaml             # Development config
├── config.docker.yaml      # Container environment config (optional)
├── Dockerfile
└── go.mod
```

## Modular monolith layout

When one binary serves several business domains, keep a single `svc` and `route` but split `handler` and `logic` by domain. `ten-admin` is the reference implementation.

```txt
my-service/
├── main.go
├── config/
│   └── config.go
├── svc/
│   └── context.go              # core infrastructure only
├── route/
│   ├── route.go                # Router + Handlers assembly
│   ├── admin.go                # AdminRoutes.Register
│   ├── user.go                 # UserRoutes.Register
│   └── common.go               # CommonRoutes.Register
├── middleware/                 # shared auth, session, permission, request crypt
├── handler/
│   ├── admin/                  # one file per domain handler
│   ├── user/
│   └── common/
├── logic/
│   ├── admin/                  # one file per domain logic
│   ├── user/
│   └── common/
├── model/                      # shared entities
├── database/
│   ├── migrate/                # AutoMigrate per domain
│   └── seed/
├── config.yaml
└── go.mod
```

- Name subpackages after the domain (`admin`, `user`, `common`) and mirror the same split in `handler/` and `logic/`.
- `route.Handlers` is the composition root: it holds `Core *svc.ServiceContext` plus every Handler; `NewHandlers(ctx, core)` builds Logic → Handler once.
- Route files group endpoints by domain (`AdminRoutes`, `UserRoutes`, `CommonRoutes`), each exposing `Register()`.
- `svc` stays identical to the monolithic application shape — adding a domain never changes the ServiceContext.

## Entry point — main.go

`main.go` loads the configuration, builds the ServiceContext, lets `route` assemble the business objects, then hands the server to a `service.ServiceGroup`:

```go
func main() {
    var cfg config.Config
    conf.MustLoad("config.yaml", &cfg, conf.UseEnv())
    if err := cfg.Validate(); err != nil {
        logger.Fatal("invalid config", logger.Err(err))
    }

    server, err := rest.NewServer(cfg.Config) // the embedded rest.Config
    if err != nil {
        logger.Fatal("create server", logger.Err(err))
    }

    ctx := context.Background()
    core, err := svc.NewServiceContext(ctx, cfg)
    if err != nil {
        logger.Fatal("init core components", logger.Err(err))
    }
    defer core.Close()

    // Logic and Handler are assembled here, never inside svc.
    if err := route.Register(server, core); err != nil {
        logger.Fatal("register routes", logger.Err(err))
    }

    sg := service.NewServiceGroup()
    server.Register(sg) // HTTP server last, so it stops before the logger flushes
    sg.Start()
}
```

- `conf.UseEnv()` expands `${VAR}` / `${VAR:-default}` in the config file, so secrets come from the environment.
- `rest.NewServer` builds the logger when `rest.Config.Logger` has any field set, installs it globally and registers a sync service; leaving it zero keeps the global default.
- Background workers (queue consumers, cron loops) are added to the same group, so they stop with the HTTP server. If you install signal handling, call `sg.Stop()` and wait for `sg.Start` to return before `core.Close()` runs.

## Layer guide

### config — config definitions

Holds only config structs; declare defaults, ranges and enums with `json` tags, and leave sensitive items empty to be supplied via environment variables:

```go
// rest.Config is embedded, not carried in a separate HTTP/Server field: conf and
// mapping flatten anonymous embedded structs, so the server keys live at the top
// level of config.yaml and main.go passes the embedded value straight to NewServer.
type Config struct {
    rest.Config
    App      App            `json:"app"`
    DB       orm.Config     `json:"db"`
    Token    token.Config   `json:"token"`
    Security SecurityConfig `json:"security"`
    Redis    redisx.Config  `json:"redis,optional"`
}
```

```yaml
# config.yaml — server keys are top level because rest.Config is embedded;
# omitted sections still get their struct-tag defaults
host: 0.0.0.0
port: 8080
readTimeout: 10s
middlewares:
  trace:
    enabled: true
    endpoint: localhost:4317
app:
  name: my-service
db:
  driver: mysql
```

```go
server, err := rest.NewServer(cfg.Config) // the embedded rest.Config
```

- Do not add a separate `Server rest.Config` / `HTTP rest.Config` field: it forces `cfg.Server.Port` at every call site and nests all server settings under one config key.
- Do not add a second `Logger` field either — the embedded `rest.Config` already provides one; an outer field would shadow it and leave two keys competing for the same `logger` section.
- Embedding promotes `rest.Config.Validate`, so `conf` validates host/port/TLS and the settings of enabled middleware automatically. A business-level `Validate` must call the embedded one first: `if err := c.Config.Validate(); err != nil { return err }`.
- Enable tracing through `middlewares.trace` (its `TraceConfig` embeds `trace.Config`): `NewServer` then starts the trace agent and stops it with the server. Mounting `resthandler.NewTraceHandler` with `server.Use` instead runs after the built-in chain and never starts the agent.

### svc — core infrastructure (ServiceContext)

Holds **only infrastructure**: configuration, connections and shared core services. It never creates business Logic or Handler, so adding a business module does not touch `svc`.

```go
type ServiceContext struct {
    Config      config.Config
    DB          *gorm.DB
    Redis       *redisx.Client      // nil when Redis is disabled
    TokenParser *token.Parser
    Storage     storage.Storage
    // …other core services: limiters, caches, authorizers
}

func NewServiceContext(ctx context.Context, cfg config.Config) (*ServiceContext, error) {
    // In dependency order: orm.New → migrations and seeds → token.NewParser
    // → redisx.New (ping) → storage.New → limiters / caches
}

func (sc *ServiceContext) Close() { /* close core services in reverse order */ }
```

- `Close` releases core resources only; business objects have no lifecycle of their own.
- Keep `ServiceContext` stable: new business modules add Logic/Handler, not fields here.

### route — assembly and route registration

`route` is the composition root: it builds each Logic from `core`, wraps it in a Handler, then registers the routes:

```go
func Register(server *rest.Server, core *svc.ServiceContext) error {
    orderLogic := logic.NewOrderLogic(core)
    orderHandler := handler.NewOrderHandler(orderLogic)

    // Global middleware (recovery, request-id, access log, trace, limits)
    // comes from rest.Config.Middlewares; route only wires handlers.
    v1 := server.Group("/api/v1")
    v1.AddRoute(rest.Route{
        Method:  http.MethodPost,
        Path:    "/orders",
        Handler: orderHandler.Create,
    })
    v1.AddRoute(rest.Route{
        Method:  http.MethodGet,
        Path:    "/orders",
        Handler: orderHandler.List,
    }, rest.WithRouteAuth(core.Config.Token.Secret))

    return nil
}
```

- Monolithic application: construct each Logic/Handler pair here. Modular monolith: aggregate them in a `Handlers` struct and keep one route file per body (see the modular monolith layout).
- Keep `route` declarative: it only wires dependencies and applies middleware; business decisions stay in `logic`.

### middleware — business middleware

Business-specific middleware (auth, audit, permission checks, context injection) implements `chain.Middleware` — `func(http.HandlerFunc) http.HandlerFunc` — and is mounted with `server.Use` (global) or `rest.WithRouteMiddleware` (per route):

```go
func Audit(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // inspect / enrich r.Context(), then hand over
        next(w, r)
    }
}
```

- Use the built-ins for common needs: `rest.WithRouteAuth` / `rest.WithAuth` (JWT), `resthandler.NewRateLimitHandler(limiter)` (rate limiting), `resthandler.NewBreakerHandler(br)` (circuit breaking), `resthandler.NewRecoveryHandler`.
- Wrap a third-party `func(http.Handler) http.Handler` middleware into `chain.Middleware` before calling `server.Use`.
- Read the authenticated identity in a handler with `token.Claim(r.Context(), "uid")`.

### handler — HTTP handlers

A Handler owns the Logic it calls (plus any narrow read-only helper it needs); it does **bind params → call Logic → unified response**. `rest.Bind` also runs the request struct's `Validate() error`, so rules that tags cannot express still fail with a mapped 400:

```go
type OrderHandler struct {
    orders *logic.OrderLogic
}

func NewOrderHandler(orders *logic.OrderLogic) *OrderHandler {
    return &OrderHandler{orders: orders}
}

func (h *OrderHandler) Create(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    var req logic.CreateOrderRequest
    if err := rest.Bind(r, &req); err != nil {
        _ = rest.ErrorJSONCtx(ctx, w, err) // 400/415 chosen from the error
        return
    }
    order, err := h.orders.Create(ctx, &req)
    if err != nil {
        _ = rest.ErrorJSONCtx(ctx, w, err)
        return
    }
    _ = rest.OkJSONCtx(ctx, w, order)
}
```

### logic — business logic layer

`NewXxxLogic(core *svc.ServiceContext)` receives the core context, or only the narrow dependencies it needs, and holds the business rules, transactions and cache usage. It may call other Logic (injected through the constructor), and pure data access belongs in `logic/store/`:

```go
type OrderLogic struct {
    db    *gorm.DB
    redis *redisx.Client
}

func NewOrderLogic(core *svc.ServiceContext) *OrderLogic {
    return &OrderLogic{db: core.DB, redis: core.Redis}
}
```

### model — data model

GORM entities (table names, comments, indexes) and shared constants. Request/response DTOs live next to the Logic that uses them.

### db — migrations and seeds

`Migrate(db)`: `AutoMigrate` all entities + seed data (super admin, built-in policies, etc.). In the modular monolith layout the same code lives in `database/migrate/` and `database/seed/`.

## Request lifecycle

```txt
HTTP request
  → rest server middleware   recovery → request-id → trace → access log → max conns → timeout / limits
  → group/route middleware   auth, audit, rate limit, breaker
  → handler                  Bind (+ Validate) → Logic → OkJSONCtx / ErrorJSONCtx
  → logic                    rules, transactions, cache
  → model / orm              SQL through GORM
HTTP response                 2xx body or mapped error status
```

Pass `r.Context()` into Logic so timeouts, cancellation and trace spans flow through every layer.

## Module mapping

| Directory | ten-go modules used |
|------|------|
| `config` | `conf` (loading / defaults / validation) |
| `svc` | `orm` · `redisx` · `token` · `storage` · `cache` (core infrastructure only) |
| `route` | `rest` (AddRoute/Group/Use) + Logic → Handler assembly |
| `handler` | `rest` (Bind / OkJSONCtx / ErrorJSONCtx) |
| `middleware` | `rest.WithRouteAuth` · `resthandler.NewRateLimitHandler` · rest built-in handlers |
| `logic` | `orm` · `redisx` · `retry` · `taskq` · `syncx` · `cast` · `hash` |
| `model` | `orm` (entities and tags) |
| `db` | `orm` (`AutoMigrate` / seeds) |
| `main.go` | `conf` · `rest` · `service` (multi-service orchestration) |

## Variations

- **Small service** (one domain, <10 endpoints): merge `handler` + `logic` into `api/`, but keep the `svc` and `route` layers so growth stays cheap.
- **Realtime**: add `ws/` (the `ws` module) for handlers and broadcasters; keep business rules in `logic` and only transport concerns in `ws/`.
- **Async work**: add `job/` (the `taskq` module) for producers/consumers and register them on the same `ServiceGroup`.
- **Hot data / shared state**: add `logic/store/` with an interface plus db and Redis implementations, so `logic` stays storage-agnostic.
- **Several binaries** (`api`, `worker`, `cli`): move entry points under `cmd/<name>/main.go` and keep `config`, `svc`, `logic` and `model` shared.

## Configuration and secrets

- Keep development defaults in `config.yaml`; put container overrides in `config.docker.yaml`.
- Never commit secrets (JWT secret, database password, cloud keys). Leave the field empty in YAML and supply `${TOKEN_SECRET}` / `${DB_PASSWORD}` with `conf.UseEnv()`.
- Validate at startup: a business `Validate` calls the embedded `c.Config.Validate()` first, then checks its own required fields.

## Review checklist

- [ ] The shape (monolithic application vs modular monolith) was confirmed with the user before choosing a layout.
- [ ] Dependencies point one way (`handler → logic → model`) and no layer imports its parent.
- [ ] `ServiceContext` holds core infrastructure only — no Logic, no Handler.
- [ ] `route` assembles Logic → Handler and contains no business rules.
- [ ] Handlers only bind, call Logic and write the response.
- [ ] `config` embeds `rest.Config` instead of duplicating server/logger fields, and contains no secrets.
- [ ] `ServiceContext.Close` releases every core resource it created (DB, Redis, caches).
- [ ] Every route is registered in `route`, with auth applied only where intended.
- [ ] Migrations and seeds run at startup and match the entities in `model`.
- [ ] `go build ./...` and `go vet ./...` pass.
