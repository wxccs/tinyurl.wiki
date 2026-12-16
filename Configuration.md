# Configuration

TinyURL is configured with CLI flags, `TU_*` environment variables, and an optional YAML config file. Minimum configuration is usually one database path or connection block.

![Configuration precedence](images/config-precedence.png)

## Precedence and file search

Configuration sources are merged in this order (highest priority first):

1. **CLI flags**
2. **Environment variables** — prefix `TU_`, with `.` and `-` replaced by `_`
3. **Config file** (`config.yaml`)
4. **Built-in defaults**

The config file search paths are:

1. `~/.config/tinyurl/`
2. `/etc/tinyurl/`
3. `/usr/etc/tinyurl/`
4. `/usr/local/etc/tinyurl/`
5. current working directory `.`

Pass `--config /path/to/config.yaml` (or `-c`) to load a specific file. When a file is loaded, the server prints `Using config file: <path>` to stderr.

## CLI flags

| Flag | Short | Default | Description |
|---|---|---|---|
| `--config` | `-c` | `$HOME/.config/tinyurl/config.yaml` search | Explicit YAML config file path |
| `--listen-address` | `-l` | `127.0.0.1` | Server listen host (maps to `server.host`) |
| `--listen-port` | `-p` | `8080` | Server listen port (maps to `server.port`) |
| `--log-level` | | `3` | Logrus level: `0`=Panic, `1`=Fatal, `2`=Error, `3`=Warn, `4`=Info, `5`=Debug, `6`=Trace |
| `--log-file` | | empty (stdout only) | Append logs to this file as well as stdout |
| `--version` | `-v` | | Show version/build/Go/OS info (available when built with a non-empty `global.Version`) |
| `--help` | `-h` | | Show usage |

> **Logger configuration:** Logrus is initialized from the `--log-level` and `--log-file` flags, not from the YAML file. The repository's `docker-compose.yaml` includes `TU_LOG_LEVEL=4`; if you need verbose server logs, ensure the process is started with `--log-level 4` (or set the entrypoint command accordingly). The default level `3` logs warnings and errors only.

## Environment variables

All keys are available as environment variables using the `TU_` prefix:

| Variable | Default | Description |
|---|---|---|
| `TU_SERVER_HOST` | `127.0.0.1` | Listen host |
| `TU_SERVER_PORT` | `8080` | Listen port |
| `TU_DATABASE_TYPE` | `sqlite` | Database backend: `sqlite`, `mysql`, or `postgres` |
| `TU_DATABASE_HOST` | empty | Database host (MySQL/PostgreSQL) |
| `TU_DATABASE_PORT` | `3306` for MySQL / `5432` for PostgreSQL | Database port; `0` resolves automatically by type |
| `TU_DATABASE_USER` | empty | Database user (MySQL/PostgreSQL) |
| `TU_DATABASE_PASSWORD` | empty | Database password (MySQL/PostgreSQL) |
| `TU_DATABASE_DBNAME` | `tinyurl` | Database name (MySQL/PostgreSQL) |
| `TU_DATABASE_PATH` | `data/tinyurl.db` | SQLite database file path |
| `TU_SHORTURL_LENGTH` | `7` | Short code length; values below 7 are clamped to 7 |
| `TU_SHORTURL_NODE_ID` | `0` | Node ID for distributed deployments; clamped to 0–15 |
| `TU_SHORTURL_MAX_EXPIRE_HOURS` | `0` | Maximum allowed expiration in hours; `0` = unlimited (negative values clamped to 0) |
| `TU_AUTH_REQUIRE_LOGIN_FOR_SHORTEN` | `false` | Require a logged-in account to create short URLs |
| `TU_AUTH_ALLOW_REGISTRATION` | `true` | Allow self-registration in the web UI / API |
| `TU_AUTH_SESSION_TTL_HOURS` | `168` | Session lifetime in hours; values ≤ 0 fall back to 168 |
| `TU_AUTH_KEYCLOAK_ENABLED` | `false` | Enable Keycloak OIDC sign-in and account linking |
| `TU_AUTH_KEYCLOAK_ISSUER` | empty | Keycloak realm issuer URL, e.g. `https://kc.example.com/realms/tinyurl` |
| `TU_AUTH_KEYCLOAK_CLIENT_ID` | empty | Keycloak client ID |
| `TU_AUTH_KEYCLOAK_CLIENT_SECRET` | empty | Keycloak client secret |
| `TU_AUTH_KEYCLOAK_REDIRECT_URL` | empty | Explicit callback URL; when empty, derived from the request host |
| `TU_AUTH_KEYCLOAK_SCOPES` | `openid profile email` | Space-separated OIDC scopes; blank values fall back to the default |
| `TU_PAGE_TITLE` | `TinyURL - Short URL Generator` | Page title shown in the browser tab and home page heading |
| `TU_BEIAN_MIIT` | empty | MIIT ICP filing number shown in the footer |
| `TU_BEIAN_MPS` | empty | MPS public security filing number shown in the footer |

## Config file reference

Create `config.yaml` in one of the search paths (or pass it with `--config`):

```yaml
server:
  host: 0.0.0.0
  port: 8080

database:
  type: sqlite          # sqlite | mysql | postgres
  host: ""              # MySQL/PostgreSQL host
  port: 0               # 0 = auto (3306 for mysql, 5432 for postgres)
  user: ""              # MySQL/PostgreSQL user
  password: ""          # MySQL/PostgreSQL password
  dbname: tinyurl       # MySQL/PostgreSQL database name
  path: data/tinyurl.db # SQLite file path

shorturl:
  length: 7             # minimum 7
  node_id: 0            # 0-15
  max_expire_hours: 0   # 0 = unlimited expiration

auth:
  require_login_for_shorten: false
  allow_registration: true
  session_ttl_hours: 168
  keycloak:
    enabled: false
    issuer: ""
    client_id: ""
    client_secret: ""
    redirect_url: ""
    scopes: "openid profile email"

page:
  title: "TinyURL - Short URL Generator"

beian:
  miit: ""
  mps: ""
```

### Validation and normalization

After loading, the server normalizes several values:

- `database.port`: if `0`, becomes `3306` for `mysql` and `5432` for `postgres`. `sqlite` leaves it at `0`.
- `shorturl.length`: clamped to at least `7`.
- `shorturl.node_id`: clamped to `0`–`15`.
- `shorturl.max_expire_hours`: negative values become `0` (unlimited).
- `auth.session_ttl_hours`: values ≤ `0` become `168`.
- `auth.keycloak.scopes`: whitespace-only values become `openid profile email`.

### Database settings

**SQLite** (default) uses the pure-Go `glebarez/sqlite` driver (no CGO). The path is relative to the process working directory unless absolute; the parent directory must exist and be writable.

```yaml
database:
  type: sqlite
  path: data/tinyurl.db
```

**MySQL** uses the DSN `user:password@tcp(host:port)/dbname?charset=utf8mb4&parseTime=True&loc=Local`:

```yaml
database:
  type: mysql
  host: mysql
  port: 3306
  user: tinyurl
  password: changeme
  dbname: tinyurl
```

**PostgreSQL** uses the DSN `host=... port=... user=... password=... dbname=... sslmode=disable`:

```yaml
database:
  type: postgres
  host: postgres
  port: 5432
  user: tinyurl
  password: changeme
  dbname: tinyurl
```

All three backends run `AutoMigrate` for `urls`, `users`, `sessions`, `oidc_states`, and `pending_keycloak_links` at startup. See **[Deployment](Deployment)** for database sizing, backups, and TLS notes.

### Short URL settings

- `shorturl.length` sets the exact code length used for generation **and** redirect validation. Values under 7 are clamped to 7. Changing the length after links are created causes existing codes with a different length to fail validation on `GET /:code`.
- `shorturl.node_id` (0–15) occupies the top 4 bits of the 64-bit generator value. Assign distinct IDs to instances sharing a database.
- `shorturl.max_expire_hours` caps both `expires_in` and `expires_at` when creating or updating links. `0` means no cap.

### Authentication settings

- `auth.require_login_for_shorten` — when `true`, `POST /api/shorten` without a valid session returns `401` (`login required`) and the UI prompts sign-in.
- `auth.allow_registration` — when `false`, `POST /api/auth/register` returns `403` and the register tab/button is hidden in the UI. Administrators can still create accounts with `tinyurl user add`.
- `auth.session_ttl_hours` — session cookie and `sessions.expires_at` lifetime; default `168` hours (7 days).
- `auth.keycloak.*` — enables "Sign in with Keycloak" and account linking. When enabled, `issuer` and `client_id` are required; the issuer must serve a discovery document with matching `issuer` and authorization/token/userinfo endpoints.

### Page and filing settings

- `page.title` is returned by `GET /api/config` and applied to the browser document title and home page heading.
- `beian.miit` and `beian.mps` render footer entries (with logos served from the embedded frontend) only when non-empty. The MPS link extracts digits from `beian.mps` for `beian.gov.cn`.

### Logging

The server writes Logrus text logs with timestamps to stdout, and additionally appends to `--log-file` when specified. Every log entry carries a `func` field such as `app.Controllers.UrlController.Shorten` for locating the code path.

```bash
./tinyurl --log-level 4 --log-file /var/log/tinyurl.log
```

## Configuration examples

### Minimal SQLite (local)

```bash
./tinyurl --listen-address 127.0.0.1 --listen-port 8080
```

### Docker with environment variables

```bash
docker run -d --name tinyurl \
  -p 8080:8080 \
  -v tinyurl-data:/app/data \
  -e TU_SERVER_HOST=0.0.0.0 \
  -e TU_SERVER_PORT=8080 \
  -e TU_DATABASE_TYPE=sqlite \
  -e TU_DATABASE_PATH=/app/data/tinyurl.db \
  -e TU_PAGE_TITLE="Example Short Links" \
  -e TU_AUTH_REQUIRE_LOGIN_FOR_SHORTEN=false \
  ghcr.io/wxccs/tinyurl:latest
```

### Keycloak enabled

```yaml
auth:
  require_login_for_shorten: false
  allow_registration: true
  session_ttl_hours: 168
  keycloak:
    enabled: true
    issuer: https://keycloak.example.com/realms/tinyurl
    client_id: tinyurl
    client_secret: replace-with-secret
    redirect_url: https://short.example.com/api/auth/keycloak/callback
    scopes: openid profile email
```

Register `https://short.example.com/api/auth/keycloak/callback` as a valid redirect URI on the Keycloak client. See **[Authentication](Authentication)** for the full flow and client settings.

### Behind a reverse proxy

```yaml
server:
  host: 127.0.0.1
  port: 8080
page:
  title: "Example Short URLs"
```

Have the proxy set `Host` and `X-Forwarded-Proto: https`. The app uses these headers to build correct short URLs and to mark session cookies `Secure`. See **[Deployment](Deployment)**.

Next: **[Web Interface](Web-Interface)**
