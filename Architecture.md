# Architecture

TinyURL is an MVC-style Go web service built with **Gin + Cobra + Viper + Gorm + Logrus**. The built Vue 3 frontend is embedded in the binary with `//go:embed web/dist`, so a single process serves the SPA, JSON API, redirects, and OIDC callbacks.

![System architecture](images/architecture.png)

## Repository layout

```text
.
├── main.go                         # //go:embed web/dist; sets global.StaticFS; calls cmd.Execute()
├── cmd/
│   ├── root.go                     # Cobra root, Viper config init, server startup & graceful shutdown
│   ├── cli.go                      # Shared openCLI/closeCLI helpers for admin commands
│   ├── user.go                     # user add|ban|unban|link|unlink|list
│   ├── url.go                      # url ban|unban|owner
│   ├── delete.go                   # delete <code>
│   └── url_test.go                 # Owner update unit tests
├── global/
│   ├── global.go                   # Log, LogLevel, LogFile, DB, Config, Generator, StaticFS
│   ├── logger.go                   # InitLogger(): Logrus text formatter, level, optional file
│   └── version.go                  # Version, GitCommit, BuildTime (injected with -ldflags)
├── app/
│   ├── Controllers/
│   │   ├── response.go             # Response envelope + response codes
│   │   ├── UrlController/
│   │   │   ├── url_controller.go   # Shorten, Redirect, expiry parsing, URL validation
│   │   │   └── url_manage.go       # List, Update
│   │   ├── AuthController/
│   │   │   ├── auth_controller.go  # Register, Login, Logout, Me, session creation
│   │   │   └── keycloak_controller.go # OIDC login/callback/link/pending/bind/unlink
│   │   └── PageController/
│   │       └── page_controller.go  # ServeIndex, GetPublicConfig, static FS holder
│   ├── Models/
│   │   ├── url.go                  # Urls table + IsExpired
│   │   ├── user.go                 # Users table + computed flags
│   │   ├── session.go              # Sessions table
│   │   └── oidc.go                 # OIDCState + PendingKeycloakLink tables
│   ├── Middlewares/
│   │   ├── auth.go                 # OptionalAuth, RequireAuth, GetCurrentUser
│   │   └── cors.go                 # Permissive CORS headers
│   └── Routes/
│       ├── routes.go               # Route registration in Setup()
│       └── routes_test.go          # HTTP integration tests
├── internal/
│   ├── config/config.go            # Viper-backed Config struct, Load(), validation
│   ├── database/database.go        # Gorm dialector selection + AutoMigrate
│   ├── shortid/generator.go        # 64-bit node|timestamp|random base62 generator
│   ├── auth/
│   │   ├── auth.go                 # Username/password validation, bcrypt, tokens, cookies
│   │   ├── link.go                 # Keycloak link/unlink account rules
│   │   └── auth_test.go
│   ├── oidc/
│   │   ├── oidc.go                 # Discovery, authorization URL, code exchange, userinfo
│   │   └── oidc_test.go
│   └── cleanup/
│       ├── cleanup.go              # Hourly cleanup worker
│       └── cleanup_test.go
├── web/                            # Vue 3 + Element Plus + vue-i18n frontend (Vite)
│   ├── src/{views,components,composables,i18n,utils}
│   └── dist/                       # Built output embedded by main.go
├── Dockerfile                      # Multi-stage: Node build → Go build → Alpine runtime
├── docker-compose.yaml             # SQLite default with MySQL/PostgreSQL examples
└── .github/workflows/release.yaml  # Tag-triggered binaries + multi-arch Docker release
```

## Startup lifecycle

`main()` → `cmd.Execute()` → Cobra root command:

1. **`main.go` init** — `//go:embed web/dist` loads the built frontend; `fs.Sub(embeddedFiles, "web/dist")` stores it in `global.StaticFS`.
2. **Cobra setup** — persistent flags are defined and bound to Viper (`server.host`, `server.port`, `log.level`, `log.file`); help/version templates are configured.
3. **`initConfig()`** (Cobra `OnInitialize`) — selects an explicit `--config` file or searches `~/.config/tinyurl/`, `/etc/tinyurl/`, `/usr/etc/tinyurl/`, `/usr/local/etc/tinyurl/`, and `.` for `config.yaml`; enables `TU_` env prefix with `.`/`-` → `_`; registers built-in defaults with `viper.SetDefault`; reads the config file.
4. **`runServer()`**:
   - initializes Logrus (`global.InitLogger`) from `--log-level` / `--log-file`;
   - loads `config.Load()` (unmarshal + validation/normalization) into `global.Config`;
   - opens the database with `database.Init(&cfg.Database)` and runs AutoMigrate into `global.DB`;
   - creates the short ID generator `shortid.NewGenerator(node_id, length)` in `global.Generator`;
   - logs auth configuration summary;
   - starts the cleanup worker goroutine (`cleanup.Start`) with a cancellable context;
   - switches Gin to release mode when log level < 5 (debug/trace keeps Gin debug mode);
   - builds a `gin.New()` engine with `gin.Logger()` and `gin.Recovery()`;
   - registers routes via `Routes.Setup(r, global.StaticFS)`;
   - starts `http.Server{Addr: host:port, Handler: r, ReadHeaderTimeout: 10s}`;
   - waits for `SIGINT`/`SIGTERM`, then shuts down HTTP with a 5-second timeout, cancels and waits for the cleanup worker, and closes the SQL database.

### Global state

`global/` holds package-level references shared across packages:

| Variable | Contents |
|---|---|
| `Log *logrus.Logger` | Shared logger initialized in `runServer` and CLI commands |
| `LogLevel`, `LogFile` | Logger settings captured from CLI flags |
| `DB *gorm.DB` | Gorm handle (also used by CLI admin commands) |
| `Config *config.Config` | Loaded and normalized configuration |
| `Generator *shortid.Generator` | Short code generator |
| `StaticFS fs.FS` | Embedded frontend filesystem |

Version variables `Version`, `GitCommit`, `BuildTime` are populated at link time via `-ldflags -X`.

## Routing and middleware

![Request lifecycle](images/request-lifecycle.png)

`Routes.Setup()` registers:

1. Global `CORS` middleware (sets `Access-Control-Allow-*`, short-circuits `OPTIONS` with `204`).
2. `PageController.SetStaticFS(staticFS)`.
3. `GET /` → `PageController.ServeIndex` (reads `index.html` from the embedded FS).
4. If the static FS is present:
   - `GET /assets/*` → `r.StaticFS("/assets", http.FS(assetsFS))`;
   - every non-directory file in the root of `web/dist/` is served at `/<filename>` with a MIME type derived from its extension. These routes are registered **before** `/:code` so files such as `favicon.svg` or `miit_logo.svg` take priority over short codes;
   - `NoRoute` returns plain-text `404 not found`.
5. `/api` group with `OptionalAuth`:
   - `POST /api/shorten` → `UrlController.Shorten`
   - `GET /api/config` → `PageController.GetPublicConfig`
   - `POST /api/auth/register` → `AuthController.Register`
   - `POST /api/auth/login` → `AuthController.Login`
   - `POST /api/auth/logout` → `AuthController.Logout`
   - `GET /api/auth/me` (RequireAuth) → `AuthController.Me`
   - `GET /api/auth/keycloak/login` → `AuthController.KeycloakLogin`
   - `GET /api/auth/keycloak/callback` → `AuthController.KeycloakCallback`
   - `GET /api/auth/keycloak/link` (RequireAuth) → `AuthController.KeycloakLink`
   - `GET /api/auth/keycloak/pending` → `AuthController.KeycloakPending`
   - `POST /api/auth/keycloak/bind` → `AuthController.KeycloakBind`
   - `POST /api/auth/keycloak/unlink` (RequireAuth) → `AuthController.KeycloakUnlink`
   - `GET /api/urls` (RequireAuth) → `UrlController.List`
   - `PUT /api/urls/:code` (RequireAuth) → `UrlController.Update`
6. `GET /:code` → `UrlController.Redirect`.

### Middleware

- **`CORS`** — allows all origins (`*`), methods `GET, POST, PUT, DELETE, OPTIONS`, and header `Content-Type`. Returns `204` for preflight `OPTIONS`. No credentials header.
- **`OptionalAuth`** — reads `tinyurl_session` cookie; if present, hashes it and loads `sessions` + `users`. Expired sessions are deleted; banned users' sessions are deleted and treated as anonymous. On success stores `*Models.User` in the Gin context under `currentUser`.
- **`RequireAuth`** — checks `GetCurrentUser(c)`; if nil, responds `401` with the JSON envelope and aborts.
- **`GetCurrentUser`** — typed accessor for the context value.

## Controllers and response envelope

`app/Controllers/response.go` defines:

```go
type Response struct {
    Code    ResponseCode `json:"code"`
    Message string       `json:"msg"`
    Data    interface{}  `json:"data"`
}
```

`NewResponse(code, msg, data).ResponseJson(httpStatus, c)` writes JSON responses. Response codes are `0` OK, `1` NOT_FOUND, `2` UNSUPPORT, `3` PARAMETERS_ERROR, `4` DATABASE_ERROR, `5` BACKEND_ERROR, `6` UNAUTHORIZED, `7` FORBIDDEN. See **[API Reference](API-Reference)** for endpoint specifics.

### URL shortening flow

`UrlController.Shorten`:

1. Bind JSON `{url, expires_in?, expires_at?}`; missing `url` → `400`.
2. If `auth.require_login_for_shorten` and no current user → `401`.
3. Validate URL: `http`/`https` with non-empty host.
4. Parse expiration (`expires_in` XOR `expires_at`; future check, ≤ 100 years, `max_expire_hours` cap). `expires_in: 0` or `expires_at: ""` means no expiration.
5. If the input URL is a short link on the same host with a valid code length, resolve it to its existing target (unless banned; expired ones are deleted).
6. If no expiration, look for an existing non-banned, non-expiring link for the same target and owner scope (`user_id = current user` or `user_id IS NULL`); return it if found.
7. Otherwise generate a code and insert; retry up to 5 times on collision.

`UrlController.Redirect` validates the code format (base62, exact length), loads the row, deletes expired rows and returns `410`, checks link and owner bans (`403`), and finally issues `302 Found`.

`UrlController.Update` enforces ownership (`404` for other users' or anonymous links), rejects banned (`403`) and expired (`410`, deleting the row) links, validates URL and expiration, applies only provided fields, and returns the updated managed link.

### Expiration parsing helpers

- `expires_in`: integer seconds; negative → error; `0` → no expiration; above `100 * 365 * 24 * 3600` → error; capped by `shorturl.max_expire_hours`.
- `expires_at`: RFC3339 string; blank → no expiration; must be in the future; capped by `max_expire_hours`.
- `PUT /api/urls/:code` uses pointer fields so `null`/omitted leaves unchanged while `""` or `expires_in: 0` clears.

## Short ID generator

![Short ID generation](images/shortid.png)

`internal/shortid/generator.go` builds a 64-bit value:

```
value = (nodeID & 0xF) << 60 | (unixSeconds & 0xFFFFFFFF) << 28 | random28
```

- **Node ID** — 4 bits (0–15), configured by `shorturl.node_id`, clamped.
- **Timestamp** — 32 bits of Unix seconds.
- **Randomness** — 28 bits from `crypto/rand`.

The value is reduced modulo `62^length`, where length is at least 7, and base62-encoded with `0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ` (left-padded with `0`). The controller retries generation up to 5 times if the unique `short_code` index rejects an insert.

## Data model

![Data model](images/data-model.png)

| Table | Key fields | Notes |
|---|---|---|
| `urls` | `id`, `short_code` (unique, ≤20), `original_url` (≤2048), `user_id` (nullable, indexed), `expires_at` (nullable, indexed), `banned`, timestamps | Anonymous links have `user_id = NULL`; `IsExpired(now)` checks `expires_at != nil && !expires_at.After(now)` |
| `users` | `id`, `username` (unique, ≤64), `password_hash` (default `''`), `keycloak_subject` (nullable, unique, ≤255), `banned`, timestamps | `keycloak_linked` and `has_password` are computed in `SyncComputed()`/`AfterFind` and serialized as JSON |
| `sessions` | `id`, `token_hash` (unique, ≤64), `user_id` (indexed), `expires_at` (indexed), `created_at` | Stores only SHA-256 of the cookie token |
| `oidc_states` | `id`, `state_hash` (unique, ≤64), `user_id` (nullable, indexed), `expires_at` (indexed), `created_at` | Single-use OIDC state; `user_id` set for account linking |
| `pending_keycloak_links` | `id`, `token_hash` (unique, ≤64), `keycloak_subject`, `username`, `expires_at` (indexed), `created_at` | Pending same-name bind confirmation (10 min) |

GORM `AutoMigrate` creates all five tables on startup. There are no SQL-level foreign key constraints defined on the Go models; relationships are maintained by application logic. Admin operations (`user ban`, `url owner`, etc.) and runtime middlewares rely on IDs in these tables.

## Cleanup worker

`internal/cleanup` provides:

- `CleanupExpiredURLs(db, now)` — deletes links with `expires_at IS NOT NULL AND expires_at <= now`.
- `CleanupExpiredSessions(db, now)` — deletes sessions with `expires_at <= now`.
- `CleanupExpiredOIDCStates(db, now)` — deletes expired OIDC states.
- `CleanupExpiredPendingKeycloakLinks(db, now)` — deletes expired pending bind records.
- `Start(ctx, db, interval)` — runs one cleanup pass immediately, then on an hourly ticker until the context is cancelled (graceful shutdown cancels it and waits).

On-access cleanup also occurs: `Redirect` deletes expired links before returning `410`; `OptionalAuth` deletes expired sessions; expired pending links are deleted when checked; expired OIDC states fail consumption.

## Logging conventions

All logging uses `global.Log` (Logrus) with a `func` field identifying the code location:

```go
global.Log.WithField("func", "app.Controllers.UrlController.Shorten").Info("short url created")
```

- Format example: `app.Controllers.AuthController.Login` (package path + function name).
- Levels follow Logrus numeric values: `0` Panic, `1` Fatal, `2` Error, `3` Warn, `4` Info, `5` Debug, `6` Trace.
- Warnings record client/validation problems, errors record database/backend/OIDC failures, info records successful state changes, and debug records verbose details.
- Sensitive values (passwords, tokens, secrets) are not logged.
- Gin logs HTTP access lines separately via `gin.Logger()`; `gin.Recovery()` handles panics.
- `--log-file` appends to a file (`0600`) using an `io.MultiWriter` alongside stdout; failure to open the file falls back to stdout with a warning.

## Error handling and shutdown

- Request handlers return JSON envelopes with appropriate HTTP status and do not panic on validation errors; unexpected backend failures produce `500` envelopes with generic messages.
- Logging of underlying errors helps operators without exposing internal details to clients.
- Graceful shutdown: `signal.Notify(SIGINT, SIGTERM)` triggers `srv.Shutdown` (5 s timeout), cleanup context cancellation, worker wait, then `sqlDB.Close()`. If HTTP shutdown times out, it logs `server forced to shutdown` before closing the database.

Next: **[Development](Development)**
