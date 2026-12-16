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
| `TU_SERVER_PUBLIC_URL` | empty | Public base URL used in verification/reset email links (e.g. `https://short.example.com`); when empty, derived from the request host and `X-Forwarded-Proto` |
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
| `TU_AUTH_REQUIRE_EMAIL_VERIFICATION` | `false` | Require a verified email before local login (accounts with no email, including CLI-created users, remain able to log in) |
| `TU_AUTH_MAX_LOGIN_ATTEMPTS` | `5` | Failed local login attempts before lockout; `0` disables lockout |
| `TU_AUTH_LOCKOUT_DURATION_MINUTES` | `15` | Account lockout duration in minutes |
| `TU_AUTH_EMAIL_VERIFICATION_TTL_HOURS` | `24` | Email verification token lifetime in hours |
| `TU_AUTH_PASSWORD_RESET_TTL_MINUTES` | `60` | Password reset token lifetime in minutes |
| `TU_AUTH_SESSION_TTL_HOURS` | `168` | Session lifetime in hours; values ≤ 0 fall back to 168 |
| `TU_AUTH_KEYCLOAK_ENABLED` | `false` | Enable Keycloak OIDC sign-in and account linking |
| `TU_AUTH_KEYCLOAK_ISSUER` | empty | Keycloak realm issuer URL, e.g. `https://kc.example.com/realms/tinyurl` |
| `TU_AUTH_KEYCLOAK_CLIENT_ID` | empty | Keycloak client ID |
| `TU_AUTH_KEYCLOAK_CLIENT_SECRET` | empty | Keycloak client secret |
| `TU_AUTH_KEYCLOAK_REDIRECT_URL` | empty | Explicit callback URL; when empty, derived from the request host |
| `TU_AUTH_KEYCLOAK_SCOPES` | `openid profile email` | Space-separated OIDC scopes; blank values fall back to the default |
| `TU_SMTP_HOST` | empty | SMTP server host; email features are disabled when host or `from` is empty |
| `TU_SMTP_PORT` | `587` | SMTP server port |
| `TU_SMTP_USERNAME` | empty | SMTP username (optional; enables PLAIN authentication when set) |
| `TU_SMTP_PASSWORD` | empty | SMTP password (secret) |
| `TU_SMTP_FROM` | empty | Sender address, e.g. `TinyURL <no-reply@example.com>` |
| `TU_SMTP_IMPLICIT_TLS` | `false` | Use implicit TLS (typically port 465) instead of opportunistic STARTTLS |
| `TU_RATE_LIMIT_ENABLED` | `true` | Enable built-in in-memory per-IP rate limiting |
| `TU_RATE_LIMIT_WINDOW_SECONDS` | `60` | Rate limit window in seconds |
| `TU_RATE_LIMIT_SHORTEN_PER_MINUTE` | `60` | `POST /api/shorten` limit per window per IP |
| `TU_RATE_LIMIT_LOGIN_PER_MINUTE` | `10` | Login / Keycloak login-start limit per window per IP |
| `TU_RATE_LIMIT_REGISTER_PER_MINUTE` | `10` | Registration limit per window per IP |
| `TU_RATE_LIMIT_PASSWORD_PER_MINUTE` | `5` | Password forgot/reset/change limit per window per IP |
| `TU_RATE_LIMIT_EMAIL_PER_MINUTE` | `5` | Email verify/resend limit per window per IP |
| `TU_PAGE_TITLE` | `TinyURL - Short URL Generator` | Page title shown in the browser tab and home page heading |
| `TU_BEIAN_MIIT` | empty | MIIT ICP filing number shown in the footer |
| `TU_BEIAN_MPS` | empty | MPS public security filing number shown in the footer |

## Config file reference

Create `config.yaml` in one of the search paths (or pass it with `--config`):

```yaml
server:
  host: 0.0.0.0
  port: 8080
  public_url: ""           # optional, e.g. https://short.example.com for email links
  trusted_proxies: []      # optional list of proxy IPs/CIDRs trusted for X-Forwarded-For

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
  require_email_verification: false
  session_ttl_hours: 168
  max_login_attempts: 5
  lockout_duration_minutes: 15
  email_verification_ttl_hours: 24
  password_reset_ttl_minutes: 60
  keycloak:
    enabled: false
    issuer: ""
    client_id: ""
    client_secret: ""
    redirect_url: ""
    scopes: "openid profile email"

smtp:
  host: ""
  port: 587
  username: ""
  password: ""
  from: ""
  implicit_tls: false

rate_limit:
  enabled: true
  window_seconds: 60
  shorten_per_minute: 60
  login_per_minute: 10
  register_per_minute: 10
  password_per_minute: 5
  email_per_minute: 5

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
- `auth.max_login_attempts`: negative values become `0` (disabled).
- `auth.lockout_duration_minutes`: values ≤ `0` become `15`.
- `auth.email_verification_ttl_hours`: values ≤ `0` become `24`.
- `auth.password_reset_ttl_minutes`: values ≤ `0` become `60`.
- `auth.keycloak.scopes`: whitespace-only values become `openid profile email`.
- `smtp.port`: values ≤ `0` become `587`.
- `rate_limit.*`: window values ≤ `0` become `60`; per-endpoint limits ≤ `0` become their defaults (`60/10/10/5/5`). Set `rate_limit.enabled: false` to disable rate limiting.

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

### Authentication, email, and rate limit settings

- `auth.require_login_for_shorten` — when `true`, `POST /api/shorten` without a valid session returns `401` (`login required`) and the UI prompts sign-in.
- `auth.allow_registration` — when `false`, `POST /api/auth/register` returns `403` and the register tab/button is hidden in the UI. Administrators can still create accounts with `tinyurl user add`.
- `auth.session_ttl_hours` — session cookie and `sessions.expires_at` lifetime; default `168` hours (7 days).
- `auth.require_email_verification` — when `true`, local login is blocked with `403 email verification required` for accounts that have a non-empty `email` and `email_verified=false`. Registration then requires an email. Accounts without an email (legacy rows, CLI-created users, Keycloak provisioned users without email) are unaffected. When SMTP is not configured, registration with an email returns `503`; a warning is logged at startup if this option is enabled without SMTP.
- `auth.max_login_attempts` / `auth.lockout_duration_minutes` — database-backed account lockout. After the configured number of consecutive failed local logins, `users.locked_until` is set for the duration and further attempts return `429` with `Retry-After`; a successful login or expiry clears the state. `0` disables lockout. Administrators can clear it with `tinyurl user unlock <username>` or `tinyurl user passwd <username>`.
- `auth.email_verification_ttl_hours` / `auth.password_reset_ttl_minutes` — token lifetimes for the single-use, SHA-256-hashed email verification and password reset tokens.
- `auth.keycloak.*` — enables "Sign in with Keycloak" and account linking. When enabled, `issuer` and `client_id` are required; the issuer must serve a discovery document with matching `issuer` and authorization/token/userinfo endpoints. Keycloak's `locale` claim (when supported) seeds the user's preferred language, and `email`/`email_verified` are stored on new provisioned users when unique and valid.
- `smtp.*` — SMTP delivery for verification and password reset emails. Email features are considered configured only when both `smtp.host` and `smtp.from` are non-empty; `smtp.password` is a secret and must not be committed. The default mode uses STARTTLS when advertised by the server; set `smtp.implicit_tls: true` for implicit TLS (commonly port 465). Verification/reset emails are rendered in the recipient's stored preferred language (`users.language`).
- `rate_limit.*` — in-memory fixed-window per-IP rate limiting for shorten, login, register, password, and email endpoints. Exceeding a limit returns HTTP `429`, JSON `code: 8`, and `Retry-After`. Limits are per process; see **[Security](Security)** for multi-instance considerations.
- `server.trusted_proxies` — proxy IPs or CIDRs (e.g. `["127.0.0.1"]`) that Gin trusts for `X-Forwarded-For` when deriving the client IP for rate limiting. Also available as comma-separated env `TU_SERVER_TRUSTED_PROXIES="127.0.0.1,172.18.0.0/16"`. When empty (default), forwarded headers are not trusted and the connection remote address is used. Gin scans `X-Forwarded-For` from right to left and skips trusted hops, returning the first untrusted address. Configure this only for reverse-proxy/ingress addresses and make sure the proxy appends or overwrites `X-Forwarded-For` with the real client; never use `0.0.0.0/0`. Invalid CIDRs log a warning and forwarded-header trust is disabled.

#### `server.trusted_proxies` in Docker and Kubernetes

**Docker / Docker Compose**

- Directly published container (`docker run -p 8080:8080`, no reverse proxy): leave `trusted_proxies: []`. Clients could spoof `X-Forwarded-For`, so forwarded headers must not be trusted. Note that Docker Desktop/NAT may present the gateway IP for all clients (e.g. `192.168.65.x` or `172.17.0.1`), so per-IP rate limiting works best behind a reverse-proxy container.
- Compose with an Nginx/Caddy/Traefik container on the same network: TinyURL sees the proxy container's IP. Find the network CIDR:

```bash
docker network inspect <project>_default --format '{{(index .IPAM.Config 0).Subnet}}'
```

```yaml
server:
  trusted_proxies:
    - 172.18.0.0/16   # replace with the actual compose network subnet
```

For tighter trust, assign the proxy a static IP on a dedicated network and trust only that address, e.g. `172.28.0.10/32`. Do not trust a bridge network shared with untrusted containers if TinyURL is also directly reachable.

**Kubernetes**

With an ingress controller in front (ingress-nginx, Traefik, etc.), TinyURL normally sees the ingress controller pod IP as `RemoteAddr`. Trust the smallest CIDR covering those pod IPs:

```bash
kubectl get pods -n ingress-nginx -o wide
kubectl get pods -n ingress-nginx -o jsonpath='{range .items[*]}{.status.podIP}{"\n"}{end}'
```

```yaml
server:
  trusted_proxies:
    - 10.244.0.0/16   # example kubeadm/Flannel/kind pod CIDR; use your cluster's actual pod CIDR
```

Typical pod CIDRs: kubeadm with Flannel/Calico `10.244.0.0/16`, k3s `10.42.0.0/16`, kind `10.244.0.0/16`; EKS with VPC CNI uses VPC subnet IPs (e.g. `10.0.0.0/16` or the relevant subnet CIDR); GKE uses per-node pod CIDRs. Use `kubectl get pods -o wide` and your CNI configuration to confirm. Or set `TU_SERVER_TRUSTED_PROXIES=10.244.0.0/16` in the Deployment env.

- If ingress runs with `hostNetwork: true`, requests may arrive from node IPs — trust the node/internal CIDR instead.
- With a service-mesh sidecar (Istio/Envoy), requests may arrive from loopback/pod addresses; verify the effective client IP and include `127.0.0.1/32`, `::1/128`, or the pod CIDR only as needed.
- When TinyURL is exposed directly via a Service/LoadBalancer without an ingress proxy, leave `trusted_proxies` empty and rely on `RemoteAddr` (or configure a proxy that sets `X-Forwarded-For`).
- `server.public_url` — optional public origin used to build email links (`<public_url>/?verify_email=...`, `<public_url>/?reset_password=...`). When empty, links use the scheme detected from TLS / `X-Forwarded-Proto` and the request `Host` header.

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

### Email verification and password reset (SMTP)

```yaml
server:
  public_url: https://short.example.com

auth:
  require_email_verification: true
  max_login_attempts: 5
  lockout_duration_minutes: 15
  email_verification_ttl_hours: 24
  password_reset_ttl_minutes: 60

smtp:
  host: smtp.example.com
  port: 587
  username: no-reply@example.com
  password: replace-with-smtp-password
  from: "TinyURL <no-reply@example.com>"
  implicit_tls: false

rate_limit:
  enabled: true
  window_seconds: 60
  shorten_per_minute: 60
  login_per_minute: 10
  register_per_minute: 10
  password_per_minute: 5
  email_per_minute: 5
```

### Behind a reverse proxy

```yaml
server:
  host: 127.0.0.1
  port: 8080
page:
  title: "Example Short URLs"
```

Have the proxy set `Host` and `X-Forwarded-Proto: https`. The app uses these headers to build correct short URLs and to mark session cookies `Secure`. To rate-limit by the real client IP, add the proxy addresses to `server.trusted_proxies` (YAML list) and ensure the proxy overwrites `X-Forwarded-For`. See **[Deployment](Deployment)**.

Next: **[Web Interface](Web-Interface)**
