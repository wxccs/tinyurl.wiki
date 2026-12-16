# TinyURL

A self-hosted URL shortener built with **Go** and **Vue 3**. It compiles into a single binary with the frontend embedded, supports SQLite, MySQL and PostgreSQL, and optionally integrates with Keycloak for OpenID Connect (OIDC) sign-in.

[![GitHub release](https://img.shields.io/github/v/release/wxccs/tinyurl)](https://github.com/wxccs/tinyurl/releases)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/wxccs/tinyurl/blob/main/LICENSE)
[![Docker image](https://img.shields.io/badge/ghcr.io-wxccs%2Ftinyurl-2496ED?logo=docker&logoColor=white)](https://github.com/wxccs/tinyurl/pkgs/container/tinyurl)

![TinyURL home page](images/home.png)

## Highlights

- **Short links** — configurable base62 short codes (minimum 7 characters, default 7) with a 64-bit node/timestamp/random generator and collision retries.
- **Expiration** — optional per-link expiration via `expires_in` seconds or an RFC3339 `expires_at`; expired links return `410 Gone` and are deleted on access, plus an hourly cleanup worker.
- **Accounts & sessions** — optional local accounts with bcrypt password hashing, HttpOnly session cookies, self-registration toggle, login-required shortening mode, and account banning.
- **Built-in abuse protection** — per-IP fixed-window rate limiting on shorten/login/register/password/email endpoints and database-backed login lockout with configurable thresholds, durations, and admin unlock.
- **Email verification & account recovery** — SMTP-delivered, localized verification and password-reset emails with single-use hashed tokens, plus self-service password change that rotates sessions.
- **Language preferences** — web registration captures the user's UI language (and all 31 UI locales), users can change it in the language selector, and verification/reset emails are rendered in that preferred language; CLI-created users default to English.
- **Keycloak OIDC** — Authorization Code flow with discovery, state protection, automatic user provisioning, same-name password confirmation, and manual link/unlink for local accounts.
- **Link management** — signed-in owners can list/search their links (search by short code or URL), see short codes linking to the full short URL, and edit the target URL or expiration.
- **CLI administration** — manage users (`add`, `ban`, `unban`, `link`, `unlink`, `list`) and links (`ban`, `unban`, `owner`, `delete`).
- **Three databases** — SQLite (pure-Go, no CGO), MySQL, and PostgreSQL, auto-migrated on startup.
- **31-language web UI** — Vue 3 + Element Plus + vue-i18n, embedded in the binary via `//go:embed web/dist`.
- **Production-friendly** — graceful shutdown on `SIGINT`/`SIGTERM`, structured logging with a per-function `func` field, multi-architecture Docker images, and release binaries for five platforms.

## Quick start

### Docker

```bash
# Using the repository's docker-compose.yaml (SQLite + named volume)
docker compose up -d

# Or run the published image directly
docker run -d --name tinyurl \
  -p 8080:8080 \
  -v tinyurl-data:/app/data \
  -e TU_SERVER_HOST=0.0.0.0 \
  -e TU_DATABASE_TYPE=sqlite \
  -e TU_DATABASE_PATH=/app/data/tinyurl.db \
  ghcr.io/wxccs/tinyurl:latest
```

Open <http://localhost:8080>.

### Binary

Download a build for your platform from [GitHub Releases](https://github.com/wxccs/tinyurl/releases), then:

```bash
./tinyurl
```

The server listens on `127.0.0.1:8080` by default. Use `--listen-address 0.0.0.0 --listen-port 8080` or the equivalent `TU_*` environment variables to expose it.

### Build from source

```bash
cd web && npm ci && npm run build && cd ..
go build -trimpath -o tinyurl .
./tinyurl
```

See **[Installation](Installation)** for all build and deployment options.

## How it works at a glance

![TinyURL architecture](images/architecture.png)

1. A request reaches the Gin HTTP server (serving both the embedded Vue SPA and JSON APIs).
2. `CORS` and `OptionalAuth` middlewares run; protected routes additionally require a valid session.
3. Controllers validate input, apply expiration and authentication policy, generate short codes through `internal/shortid`, and persist through GORM.
4. `GET /:code` redirects with `302 Found`, or responds with `410` (expired and deleted), `403` (banned link or banned owner), `404` (missing), or `400` (invalid format).
5. Sensitive endpoints are rate limited per IP (`429` + `Retry-After`) and local logins lock out after repeated failures; email verification and password reset use single-use hashed tokens delivered over SMTP in the user's preferred language.
6. An hourly cleanup worker removes expired links, sessions, OIDC states, pending Keycloak links, email verification tokens, and password reset tokens.

## Documentation

| Page | What you will find |
|---|---|
| **[Installation](Installation)** | Releases, Docker, Docker Compose, building from source, and version injection |
| **[Configuration](Configuration)** | Precedence rules, every flag / environment variable / config key, validation, and examples |
| **[Web Interface](Web-Interface)** | Annotated screenshots of the home page, shortening flow, authentication dialogs, My Links, locales, and mobile layout |
| **[API Reference](API-Reference)** | Every HTTP endpoint, request/response payloads, error codes, cookies, and `curl` examples |
| **[Authentication](Authentication)** | Local accounts, sessions, Keycloak OIDC flows, account linking, CLI user management, and security notes |
| **[CLI Reference](CLI-Reference)** | Server flags and all `user`, `url`, and `delete` subcommands with examples |
| **[Deployment](Deployment)** | Single-node and multi-node topologies, reverse proxies, HTTPS, backups, and CI/CD |
| **[Architecture](Architecture)** | Directory layout, startup lifecycle, routing, short ID algorithm, database schema, cleanup worker, and logging |
| **[Development](Development)** | Frontend dev server, TDD workflow, test suite, conventions, and release process |
| **[Security](Security)** | Password/session design, cookie flags, URL validation, OIDC hardening, and operational hardening |
| **[Troubleshooting](Troubleshooting)** | Solutions for common configuration, database, proxy, auth, and Keycloak issues |

## Tech stack

| Layer | Technology |
|---|---|
| Language | Go 1.26+ (go.mod requires 1.26.10; official builds use 1.27.5) |
| HTTP | Gin |
| CLI | Cobra |
| Configuration | Viper (flags > `TU_*` env vars > YAML > defaults) |
| ORM / database | Gorm with SQLite (pure-Go), MySQL, PostgreSQL |
| Logging | Logrus, with a `func` field on every log entry |
| Frontend | Vue 3, Element Plus, vue-i18n (31 locales), Vite |
| Auth | Local bcrypt + opaque session tokens, login lockout, email verification & reset tokens, self-service password change; Keycloak OIDC Authorization Code flow |
| Email / i18n | Go standard library `net/smtp` (STARTTLS / implicit TLS); built-in email templates for all 31 locales |

## License

MIT — see [LICENSE](https://github.com/wxccs/tinyurl/blob/main/LICENSE).
