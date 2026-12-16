# Development

This guide covers the local toolchain, test suite, conventions, and release flow.

## Prerequisites

| Tool | Version |
|---|---|
| Go | `go.mod` declares Go 1.26.10; CI and Docker builds use Go 1.27.5 |
| Node.js / npm | Node.js 22+ (CI uses 22; local builds with newer Node may work) |
| SQLite | Not required — SQLite is pure-Go (`glebarez/sqlite`) |
| Docker | Optional, for container builds and integration testing |

No CGO is needed: the production build sets `CGO_ENABLED=0` and uses a pure-Go SQLite driver.

## Project layout

TinyURL uses an MVC-style layout for the Go backend:

- `app/Controllers/<NameController>/` — controllers in their own subdirectories (`UrlController`, `AuthController`, `PageController`). Shared response helpers live in `app/Controllers/response.go`.
- `app/Models/` — Gorm models (`Url`, `User`, `Session`, `OIDCState`, `PendingKeycloakLink`).
- `app/Middlewares/` — Gin middleware (`CORS`, `OptionalAuth`, `RequireAuth`).
- `app/Routes/` — route registration in `Routes.Setup()`.
- `internal/` — domain packages (`config`, `database`, `shortid`, `auth`, `oidc`, `cleanup`).
- `global/` — process-wide singletons and version variables.
- `cmd/` — Cobra commands for the server and admin CLI.
- `web/` — Vue 3 SPA source.

See **[Architecture](Architecture)** for details.

## Frontend development

The Go binary embeds the built frontend from `web/dist`. `web/dist` is ignored by Git, so build it before `go build` or run tests that compile the root package.

```bash
cd web
npm ci
npm run build
```

For live frontend development, run the Vite dev server with the API served by Go:

```bash
# Terminal 1 — Go API server on 127.0.0.1:8080
go run .

# Terminal 2 — Vite dev server (proxies /api to http://localhost:8080)
cd web
npm run dev
```

Vite config highlights:

- Vue plugin, `unplugin-auto-import`, and `unplugin-vue-components` with `ElementPlusResolver` (Element Plus components/APIs auto-imported).
- Dev proxy: `/api` → `http://localhost:8080` (`changeOrigin: true`).
- Build output: `web/dist`, assets under `web/dist/assets`, base `/`.

### Frontend components

| File | Purpose |
|---|---|
| `src/views/Home.vue` | Loads `/api/config` and `/api/auth/me`, handles Keycloak bind query, composes nav and dialogs |
| `src/components/UrlForm.vue` | URL input, expiration picker, shorten request, result and copy button |
| `src/components/AuthDialog.vue` | Login/register tabs plus optional Keycloak login button |
| `src/components/MyLinksDialog.vue` | User link table and edit dialog |
| `src/components/KeycloakBindDialog.vue` | Same-name binding password confirmation |
| `src/components/LanguageSelector.vue` | Locale dropdown backed by vue-i18n |
| `src/components/AppFooter.vue` | MIIT/MPS filing footer from `/api/config` |
| `src/composables/useAuth.js` | Reactive auth state and API calls |
| `src/api.js` | Fetch wrapper returning `{ok, status, data}` |
| `src/i18n/index.js` | Locale detection, lazy loading, RTL handling |

### Adding a locale

1. Add a JSON file at `web/src/i18n/locales/<code>.json` matching `en.json` keys.
2. Add the code and display name to `SUPPORTED_LOCALES` in `web/src/i18n/index.js`.
3. If the language is right-to-left, add it to `RTL_LOCALE_CODES`.
4. Rebuild the frontend (`npm run build`).

## Backend development

### Build and run

```bash
# Build frontend once (required for //go:embed web/dist)
cd web && npm run build && cd ..

# Run the server
go run .

# Run with explicit config
go run . --config config.yaml

# CLI examples
go run . user list
go run . url ban <code>
```

### TDD workflow

Development follows a test-driven workflow: write or update a failing test first, implement the smallest change to pass, then refactor. The repository's tests are fast and use in-memory SQLite plus `httptest` servers, so the full suite runs in seconds:

```bash
go test ./...
```

Current test packages:

| Package | File | Focus |
|---|---|---|
| `app/Routes` | `routes_test.go` | End-to-end HTTP behavior with a real Gin engine, in-memory SQLite, cookie jar, and httptest server: shortening, redirects, auth, Keycloak-related flows, URL management, bans, config |
| `cmd` | `url_test.go` | `updateURLOwner` ownership changes/clearing and not-found errors |
| `internal/auth` | `auth_test.go` | Username/password validation, password hashing/checking, token generation and hashing |
| `internal/oidc` | `oidc_test.go` | Discovery validation, authorization URL building, code exchange, userinfo against httptest providers |
| `internal/cleanup` | `cleanup_test.go` | Expired URL/session/OIDC state/pending link deletion |

Test conventions:

- Use `t.Helper()` in setup helpers.
- Use unique in-memory SQLite DSNs (`file:<name>_test_<n>?mode=memory&cache=shared`) with an atomic counter to isolate parallel packages/tests, and close the SQL DB in `t.Cleanup`.
- Use `httptest` + cookie jars for HTTP tests; configure `CheckRedirect` to return `http.ErrUseLastResponse` when asserting `302` redirects.
- Use `global.Log` initialized to discard output in tests.
- Tests reset `global.DB`, `global.Config`, and `global.Generator` through `newTestEnv` style helpers.

### Configuration in tests and local runs

Viper is configured in `cmd/root.go` during Cobra initialization. For local runs, use a `config.yaml` or environment variables:

```bash
TU_SERVER_PORT=18080 TU_DATABASE_PATH=/tmp/tinyurl-test.db go run .
```

Remember `web/dist` must exist before compiling the root package because of `//go:embed`.

## Conventions

### Code style

- Run `gofmt` on all Go files before and after changes.
- Prefer Go standard library APIs; avoid adding dependencies unless necessary.
- Follow existing MVC directories and naming: controllers in `app/Controllers/<Name>Controller/`, models in `app/Models/`, middleware in `app/Middlewares/`.
- Use the shared `Controllers.NewResponse(...).ResponseJson(...)` envelope for JSON responses.
- Keep new files free of copyright headers.
- Frontend uses Vue 3 `<script setup>` and Element Plus.

### Logging

Every log statement uses `global.Log` and includes a `func` field formatted as `<package path>.<function name>`:

```go
global.Log.WithField("func", "app.Controllers.UrlController.Shorten").Info("short url created")
```

- Add `Info` (4) for successful state changes, `Warn` (3) for validation/client errors, `Error` (2) for backend failures, `Debug` (5) for diagnostics; `Trace` (6) is the highest verbosity.
- Never log passwords, tokens, client secrets, or other credentials.
- `--log-level` controls output; debug/trace keeps Gin in debug mode, while lower levels switch Gin to release mode.

### Commits and pull requests

- Commit messages use `type(scope): description` in English, e.g. `fix(config): register all database keys with SetDefault for env var unmarshal` or `feat(auth): add keycloak linking`.
- Keep changes focused; include tests for behavior changes.
- Update README/wiki documentation when configuration, API behavior, or CLI output changes.

## Release process

1. Ensure `go test ./...` passes and the frontend build is current.
2. Tag a semantic version matching `v*`:

```bash
git tag v0.1.0
git push origin v0.1.0
```

3. The GitHub Actions workflow `.github/workflows/release.yaml` builds:
   - binaries for linux/amd64, linux/arm64, darwin/amd64, darwin/arm64, windows/amd64;
   - `.tar.gz` (Unix) and `.zip` (Windows) archives uploaded to GitHub Releases with generated notes;
   - a multi-arch Docker image pushed to `ghcr.io/wxccs/tinyurl` with tags `vX.Y.Z`, `X.Y`, `X`, and `latest`.

4. Build metadata is injected with:

```bash
-X 'github.com/wxccs/tinyurl/global.Version=<tag>'
-X 'github.com/wxccs/tinyurl/global.BuildTime=<UTC RFC3339>'
-X 'github.com/wxccs/tinyurl/global.GitCommit=<commit SHA>'
```

`--version` displays Version, Build Time, Git Revision, Go version, and OS/Arch.

## Documentation maintenance

Project documentation should stay in sync with code:

- **Configuration changes** → update `Configuration.md` defaults/env/config tables.
- **API changes** → update `API-Reference.md` and `Authentication.md`.
- **CLI changes** → update `CLI-Reference.md`.
- **Schema/architecture changes** → update `Architecture.md` and diagrams.

Next: **[Security](Security)**
