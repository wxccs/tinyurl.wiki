# Deployment

TinyURL is a single static binary. A deployment consists of the binary (or Docker container), a database, and optionally a reverse proxy and Keycloak.

![Deployment topology](images/deployment.png)

## Deployment options

| Mode | Database | Instances | Notes |
|---|---|---|---|
| Single node | SQLite | 1 | Simplest; persisted file (e.g. Docker volume) |
| Single node | MySQL / PostgreSQL | 1 | Recommended for larger traffic and backups |
| High availability | MySQL / PostgreSQL | 2+ | Assign distinct `shorturl.node_id` per instance; share DB and Keycloak config |

Sessions, links, OIDC states, pending links, email verification tokens, password reset tokens, and account lockout state are all stored in the database, so instances do not need sticky sessions when sharing MySQL/PostgreSQL. Built-in per-IP rate-limit counters are in-memory per instance; add shared limits at the reverse proxy/WAF if you need a single global budget.

## Single-node SQLite

### Docker Compose (recommended)

The repository's `docker-compose.yaml` runs the published image with SQLite on a named volume:

```yaml
services:
  tinyurl:
    image: ghcr.io/wxccs/tinyurl:latest
    container_name: tinyurl
    ports:
      - "8080:8080"
    volumes:
      - tinyurl-data:/app/data
    environment:
      - TU_SERVER_HOST=0.0.0.0
      - TU_SERVER_PORT=8080
      - TU_DATABASE_TYPE=sqlite
      - TU_DATABASE_PATH=/app/data/tinyurl.db
      - TU_SHORTURL_LENGTH=7
      - TU_SHORTURL_NODE_ID=0
    restart: unless-stopped

volumes:
  tinyurl-data:
```

```bash
docker compose up -d
```

SQLite uses a pure-Go driver (no CGO). Ensure the directory containing `TU_DATABASE_PATH` exists and is writable by `appuser` (UID created inside the image). If you bind-mount a host directory instead of a named volume, fix ownership or permissions so the container user can write the database file and its journal files.

### Bare metal / systemd

```ini
# /etc/systemd/system/tinyurl.service
[Unit]
Description=TinyURL short URL service
After=network-online.target
Wants=network-online.target

[Service]
User=tinyurl
Group=tinyurl
WorkingDirectory=/var/lib/tinyurl
Environment=TU_SERVER_HOST=127.0.0.1
Environment=TU_SERVER_PORT=8080
Environment=TU_DATABASE_TYPE=sqlite
Environment=TU_DATABASE_PATH=/var/lib/tinyurl/tinyurl.db
ExecStart=/usr/local/bin/tinyurl --log-level 4
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/tinyurl

[Install]
WantedBy=multi-user.target
```

The server handles `SIGTERM`, stops accepting requests, waits up to 5 seconds for in-flight HTTP requests, stops the cleanup worker, and closes the database.

## External databases

### MySQL

```yaml
database:
  type: mysql
  host: mysql
  port: 3306
  user: tinyurl
  password: changeme
  dbname: tinyurl
```

The DSN uses `charset=utf8mb4&parseTime=True&loc=Local`. Create the database and grant the user privileges before first start:

```sql
CREATE DATABASE tinyurl CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'tinyurl'@'%' IDENTIFIED BY 'changeme';
GRANT ALL PRIVILEGES ON tinyurl.* TO 'tinyurl'@'%';
```

### PostgreSQL

```yaml
database:
  type: postgres
  host: postgres
  port: 5432
  user: tinyurl
  password: changeme
  dbname: tinyurl
```

The DSN uses `sslmode=disable`. If your PostgreSQL requires TLS, terminate/forward connections appropriately or use network isolation between TinyURL and the database; the bundled DSN does not expose SSL parameters.

### Schema migration

On every startup `AutoMigrate` creates/updates:

- `urls`
- `users` (including `email`, `email_verified`, `language`, `failed_login_attempts`, `locked_until`)
- `sessions`
- `oidc_states`
- `pending_keycloak_links`
- `email_verification_tokens`
- `password_reset_tokens`

Back up the database before upgrading, especially for major versions. GORM AutoMigrate adds missing columns/indexes; it does not roll back removed columns.

## Reverse proxy and HTTPS

Terminate TLS at a reverse proxy and forward both the original host and protocol so TinyURL can:

- build `short_url` values with the correct external scheme/host;
- set `Secure` on session and OIDC cookies;
- derive the Keycloak callback URL when `auth.keycloak.redirect_url` is empty.

> **Rate limiting behind a proxy:** TinyURL's built-in rate limiter uses the client IP from Gin. By default, forwarded headers are not trusted. Add your proxy addresses to `server.trusted_proxies` in `config.yaml` (for example `trusted_proxies: ["127.0.0.1"]`) or `TU_SERVER_TRUSTED_PROXIES=127.0.0.1,172.18.0.0/16`, and ensure the proxy sets/overwrites `X-Forwarded-For` with the real client address (Nginx `$proxy_add_x_forwarded_for` appends it, `$remote_addr` replaces it; Gin scans from right to left and skips trusted hops). Docker Compose: use the proxy container IP or compose network subnet (e.g. `172.18.0.0/16`). Kubernetes: use the ingress-controller pod IP CIDR (e.g. `10.244.0.0/16`), or node IP CIDR if ingress uses `hostNetwork`; see the Docker/Kubernetes examples in **[Configuration](Configuration)**. If you use a CDN in front of Nginx, configure Nginx's real-IP module so the rightmost untrusted address is the client.

### Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name short.example.com;

    ssl_certificate     /etc/letsencrypt/live/short.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/short.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name short.example.com;
    return 301 https://$host$request_uri;
}
```

### Caddy

```caddyfile
short.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Caddy automatically sets `Host` and `X-Forwarded-Proto`. For Nginx or other proxies, forwarding `X-Forwarded-Proto` (first value is parsed) is essential for `Secure` cookies. If TinyURL runs with `server.trusted_proxies` configured for rate limiting, verify that `c.ClientIP()` sees the real client address in logs/rate-limit behavior.

> The Go HTTP server has a 10-second `ReadHeaderTimeout` and no body-size limit or timeout beyond that. If exposed directly to untrusted clients, add request limits/timeouts at the proxy or firewall; limiting login/register/shorten request rates at the proxy is also recommended.

## Horizontal scaling

To run multiple instances:

1. Use a shared MySQL or PostgreSQL database.
2. Give each instance a unique `shorturl.node_id` from `0` to `15` (4 bits in the short ID). Duplicate node IDs increase collision likelihood, though inserts still retry on unique-index collisions up to 5 times.
3. Configure the same `shorturl.length` (and keep it unchanged), `auth.session_ttl_hours`, and Keycloak settings on all instances.
4. Ensure all instances share the same `auth.keycloak.client_secret`/redirect URL and reach Keycloak.
5. Load-balance across instances; sticky sessions are not required because sessions are database-backed.

```yaml
# instance A
server: { host: 0.0.0.0, port: 8080 }
shorturl: { node_id: 0 }
database:
  type: postgres
  host: postgres
  user: tinyurl
  password: changeme
  dbname: tinyurl
```

```yaml
# instance B
server: { host: 0.0.0.0, port: 8081 }
shorturl: { node_id: 1 }
database:
  type: postgres
  host: postgres
  user: tinyurl
  password: changeme
  dbname: tinyurl
```

## Backups and recovery

### SQLite

Stop the container/process briefly, or use SQLite's online backup mechanism, and copy the database file (and any `-wal`/`-shm` files if present).

```bash
# Graceful stop
docker compose stop tinyurl
docker run --rm -v tinyurl-data:/data -v "$PWD:/backup" alpine \
  tar czf /backup/tinyurl-db-$(date +%F).tar.gz -C /data .
docker compose start tinyurl
```

Do not copy a live SQLite file while writes are in flight without a consistent snapshot method.

### MySQL / PostgreSQL

Use native dumps:

```bash
# MySQL
mysqldump --single-transaction -u tinyurl -p tinyurl > tinyurl-$(date +%F).sql
# PostgreSQL
pg_dump -U tinyurl tinyurl > tinyurl-$(date +%F).sql
```

Restore into an empty database, then start TinyURL; migrations run automatically.

## Configuration and secrets in production

Prefer environment variables or a root-readable YAML file over CLI flags for secrets:

```yaml
# /etc/tinyurl/config.yaml (mode 0600, owner tinyurl)
server:
  host: 127.0.0.1
  port: 8080
database:
  type: postgres
  host: postgres
  port: 5432
  user: tinyurl
  password: "replace-with-strong-password"
```

> Viper does not expand `${VAR}` placeholders inside YAML. Supply secrets through `TU_*` environment variables (for example `TU_DATABASE_PASSWORD`) or place the real value in a protected config file.

Examples:

```bash
export TU_DATABASE_PASSWORD='strong-secret'
export TU_AUTH_KEYCLOAK_CLIENT_SECRET='keycloak-secret'
```

Remember that `--log-level`/`--log-file` are CLI flags, and the server defaults to warning-level logs (`3`). Use `--log-level 4` for info logs.

## SMTP and account email

Email verification and password reset require SMTP configuration:

```yaml
server:
  public_url: https://short.example.com

smtp:
  host: smtp.example.com
  port: 587
  username: no-reply@example.com
  password: replace-with-smtp-password
  from: "TinyURL <no-reply@example.com>"
  implicit_tls: false    # true for implicit TLS, usually port 465

auth:
  require_email_verification: false
  email_verification_ttl_hours: 24
  password_reset_ttl_minutes: 60
  max_login_attempts: 5
  lockout_duration_minutes: 15

rate_limit:
  enabled: true
  window_seconds: 60
  shorten_per_minute: 60
  login_per_minute: 10
  register_per_minute: 10
  password_per_minute: 5
  email_per_minute: 5
```

- Set `server.public_url` when behind a proxy or when the external host/scheme cannot be derived reliably from the request, so email links point at the correct origin.
- Keep `smtp.password` in environment variables (`TU_SMTP_PASSWORD`) or a protected `config.yaml`. Never commit it.
- Without SMTP configured (`smtp.host` or `smtp.from` empty), email actions are hidden in the UI and endpoints return `503 email service is not configured`. If `require_email_verification=true` without SMTP, startup logs a warning and registration with an email cannot complete; configure SMTP first.
- Account lockout state is shared through the database; clear a locked account with `tinyurl user unlock <username>` (or reset its password with `tinyurl user passwd <username>`).
- Built-in rate limiting is per instance and keyed by client IP; configure `server.trusted_proxies` (YAML list) behind a reverse proxy, and keep proxy/WAF throttling for multi-instance or stronger abuse protection. Email templates are rendered in each user's preferred language, so no extra localization deployment step is needed.

## Logging and monitoring

- **Liveness/readiness probe:** `GET /api/config` returns `200` JSON when the server is up (it does not query the database, so it is a liveness probe; check the database separately in orchestration).
- **Logs:** stdout plus optional `--log-file`. Gin request logs (`gin.Logger()`) and Logrus structured entries with a `func` field are emitted. Adjust verbosity with `--log-level` (`4` info, `5` debug, `6` trace).
- **Cleanup worker:** runs once at startup and hourly thereafter; logs counts for expired links, sessions, OIDC states, pending Keycloak links, email verification tokens, and password reset tokens when > 0. Security events such as failed logins, lockouts, rate-limit rejections, password changes/resets, email verification, and email sends are logged without secrets.
- **Disk:** watch SQLite volume size for link/session growth; the cleanup worker deletes expired rows.

## CI/CD and releases

`.github/workflows/release.yaml` runs on pushed tags matching `v*`:

1. **Build binaries** (`build-binaries` job) on Ubuntu for:
   - linux/amd64, linux/arm64
   - darwin/amd64, darwin/arm64
   - windows/amd64
   Each job builds the frontend with Node 22 and the Go binary with Go 1.27.5, `CGO_ENABLED=0`, `-trimpath`, static external linker flags, and injected version metadata (`Version` = tag, `BuildTime` = UTC time, `GitCommit` = commit SHA).
2. **Release** (`release` job) packages `.tar.gz` for Unix and `.zip` for Windows, uploads them to GitHub Releases, and generates release notes.
3. **Docker** (`docker` job) builds and pushes a multi-arch (`linux/amd64`, `linux/arm64`) image to `ghcr.io/wxccs/tinyurl` with semver tags (`vX.Y.Z`, `major.minor`, `major`) and `latest`.

```bash
git tag v0.1.0
git push origin v0.1.0
```

## Upgrade checklist

1. Back up the database.
2. Review release notes and any configuration changes (the upgrade adds `users.email`, `users.email_verified`, `users.language`, `users.failed_login_attempts`, `users.locked_until` and the `email_verification_tokens`/`password_reset_tokens` tables via AutoMigrate; existing users default to language `en` and no email).
3. Pull/download the new binary or image.
4. For SQLite, stop the old process gracefully before swapping binaries; migrations run on startup.
5. For external databases, migration runs automatically on first start of the new version.
6. Verify `GET /api/config`, create/test a short link, and check `docker logs` / journal logs.
7. If rolling out multiple instances, upgrade all instances so schema expectations match.

Next: **[Architecture](Architecture)**
