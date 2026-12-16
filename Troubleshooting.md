# Troubleshooting

This page collects common problems and their causes. When investigating, run the server with info/debug logging (`--log-level 4` or `5`) and inspect `docker logs` or your process logs.

## Server startup and networking

### The server is not reachable from another machine or container

The default listen address is `127.0.0.1`. Set it to all interfaces:

```bash
./tinyurl --listen-address 0.0.0.0 --listen-port 8080
```

or:

```bash
export TU_SERVER_HOST=0.0.0.0
export TU_SERVER_PORT=8080
```

In Docker, the published port will not work unless the process binds `0.0.0.0` inside the container (the repository `docker-compose.yaml` sets `TU_SERVER_HOST=0.0.0.0`).

### `bind: address already in use`

Another process is using the port. Pick another `--listen-port` / `TU_SERVER_PORT`, or stop the conflicting process:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

### `--version` fails with `unknown flag: --version`

The Cobra version flag is only registered when `global.Version` is non-empty. A plain `go build` does not inject it. Build with version metadata:

```bash
go build -trimpath \
  -ldflags="-X 'github.com/wxccs/tinyurl/global.Version=v0.1.0'" \
  -o tinyurl .
```

Release binaries already include full metadata.

### `go build` fails with `pattern web/dist: no matching files found`

The frontend output is ignored by Git and must be built before compiling the Go binary because `main.go` embeds `web/dist`:

```bash
cd web && npm ci && npm run build && cd ..
go build -trimpath -o tinyurl .
```

## Configuration

### Config file is ignored

- Check the search paths: `~/.config/tinyurl/config.yaml`, `/etc/tinyurl/`, `/usr/etc/tinyurl/`, `/usr/local/etc/tinyurl/`, and `./config.yaml`. The filename must be `config.yaml`.
- Or pass an explicit file: `tinyurl --config /path/to/config.yaml`.
- When loaded, the process prints `Using config file: <path>` to stderr.
- Remember precedence: CLI flags > `TU_*` environment variables > config file > defaults. A changed flag or env var overrides the file.
- Environment variables use the `TU_` prefix with dots and dashes replaced by underscores, e.g. `auth.keycloak.client_id` → `TU_AUTH_KEYCLOAK_CLIENT_ID`.

### Environment variable has no effect

- Verify exact names (see the table in **[Configuration](Configuration)**).
- Boolean values must be parseable (`true`/`false`); numeric fields must be numbers.
- Logger settings are read from `--log-level` and `--log-file` flags rather than environment variables/config YAML. If logs look too quiet (default level 3 = Warn), start the server with `--log-level 4`.
- Viper does not expand `${VAR}` inside YAML values; use real environment variables for secrets.

### Database port is wrong

When `database.port` is `0` or omitted, config validation sets `3306` for MySQL and `5432` for PostgreSQL. Set the port explicitly if you use a non-standard port. `sqlite` ignores host/port/user/password/dbname.

## Database

### SQLite: `unable to open database file: out of memory (14)`

SQLite reports this when it cannot open or create the database file (commonly a missing directory, unwritable path, or wrong container ownership).

- Ensure the parent directory exists and is writable by the process user.
- In Docker, the image runs as non-root `appuser`. When bind-mounting a host directory over `/app/data`, its ownership may not match; use a named volume or fix permissions/ownership, or verify the mount allows writes.
- Use an absolute path inside the container, e.g. `TU_DATABASE_PATH=/app/data/tinyurl.db`.

### MySQL / PostgreSQL connection fails

- Confirm host, port, user, password, `dbname`, and that the database exists and is reachable from the server/container.
- MySQL DSN is built as `user:password@tcp(host:port)/dbname?charset=utf8mb4&parseTime=True&loc=Local`.
- PostgreSQL DSN is built as `host=... port=... user=... password=... dbname=... sslmode=disable`. TLS to PostgreSQL is not configured by the built-in DSN; if your database requires TLS, adjust network/proxy or database settings accordingly.
- Check container networking (e.g. use the compose service name as `database.host`, not `localhost`, from inside a container).

### Schema errors after upgrade

Back up the database before upgrading. AutoMigrate runs on startup and adds new tables/columns/indexes; it does not roll back changes. If a migration fails, inspect the startup error log, verify the database user has DDL privileges, and restore from backup if needed.

## Short links and redirects

### `GET /:code` returns `400 invalid short url`

The code must consist only of base62 characters (`0-9`, `a-z`, `A-Z`) and be **exactly** `shorturl.length` characters long. Changing `shorturl.length` after links were created makes older codes of a different length fail this check. Keep the length stable.

### Link returns `410 short url expired`

The link's `expires_at` has passed. The server deletes the row when accessed and responds `410`. This is expected; create a new link. Expired links are also removed by the hourly cleanup worker even if never accessed.

### Link returns `403 short url is banned`

An administrator banned the code (`tinyurl url ban <code>`) or banned the link owner (`tinyurl user ban <username>`). Check status and undo:

```bash
tinyurl url unban <code>
tinyurl user unban <username>
```

### Link returns `404 short url not found`

The code was deleted (`tinyurl delete <code>`), never existed, or was expired and already deleted on an earlier request.

### Shortening returns `401 login required`

`auth.require_login_for_shorten` is enabled. Sign in first (the web UI opens the login dialog), or disable the setting.

### Shortening returns `expires_at must be in the future` or `expiration exceeds maximum...`

- `expires_at` must be RFC3339 and later than the current UTC time.
- `expires_in` and `expires_at` cannot both be sent.
- If `shorturl.max_expire_hours` is greater than `0`, both fields are capped to that duration from now. Set it to `0` for unlimited expiration.

### Creating a link returns an existing code instead of a new one

When no expiration is requested, TinyURL reuses an existing non-banned, non-expiring link with the same target URL and the same owner scope (signed-in user, or anonymous). Send an expiration or a different owner context if you need a distinct short code. Links with expiration are never deduplicated.

## Accounts, sessions, and access

### Registration is disabled

`auth.allow_registration` is `false` (the API returns `403 registration is disabled` and the UI hides registration). Either enable it or create users with the CLI: `tinyurl user add <username> --password '...'`.

### Login fails with `invalid username or password`

- Usernames are lowercased and trimmed; use the normalized username.
- Passwords are case-sensitive and must satisfy the 8-character / 72-byte rules when created.
- Unknown usernames and wrong passwords return the same error by design.

### Login fails with `account is banned`

The account was banned with `tinyurl user ban <username>`. Use `tinyurl user unban <username>`.

### Signed in but `GET /api/auth/me` returns `401`, or session does not persist behind a proxy

- Check cookies are enabled and not blocked.
- `tinyurl_session` is `HttpOnly`, `SameSite=Lax`, and becomes `Secure` when TLS or `X-Forwarded-Proto: https`. If you terminate TLS at a proxy, make sure it forwards `X-Forwarded-Proto: https` and preserves the `Host` header; otherwise cookies may not be set as expected or redirects bounce between schemes/hosts.
- Sessions expire after `auth.session_ttl_hours` (default 168 h); log in again.
- Banning a user deletes all their sessions.

### `PUT /api/urls/:code` returns `404` for a link I can see somewhere

Links are only editable by their owner. Anonymous links (`user_id IS NULL`) and links owned by another account return `404` (not `403`) to avoid revealing existence. Check ownership and transfer/clear it if needed:

```bash
tinyurl url owner <code> <username>
tinyurl url owner <code> -
```

The **My Links** dialog lists only the signed-in user's links and disables editing for banned links.

## Keycloak / OIDC

### Keycloak login or link returns `404 keycloak is not enabled`

Enable Keycloak:

```bash
TU_AUTH_KEYCLOAK_ENABLED=true
```

(or `auth.keycloak.enabled: true` in YAML).

### `500 keycloak configuration is incomplete`

When enabled, `auth.keycloak.issuer` and `auth.keycloak.client_id` must be non-empty.

### `500 failed to contact keycloak`

TinyURL could not fetch or validate `{issuer}/.well-known/openid-configuration`:

- Confirm the issuer URL is reachable **from the TinyURL server/container** (not just your browser) and uses HTTPS correctly.
- The issuer must be the realm URL, e.g. `https://keycloak.example.com/realms/tinyurl`, with no `/auth` or trailing garbage unless your realm actually uses that path.
- The document's `issuer` field must exactly match the configured issuer (trailing slash differences are normalized; other path differences are rejected).
- Check clock/network/TLS trust for the Keycloak certificate.

### Keycloak shows `Invalid parameter: redirect_uri` or `redirect_uri_mismatch`

Register the exact callback URI in the Keycloak client's Valid Redirect URIs:

```
https://<your-tinyurl-host>/api/auth/keycloak/callback
```

If you set `auth.keycloak.redirect_url`, it must match both Keycloak's valid URI and the URL TinyURL sends in the token exchange. Without it, TinyURL derives the callback from `Host` and `X-Forwarded-Proto`; behind a proxy, configure it explicitly.

### Callback returns `400 invalid state`

- The `tinyurl_kc_state` cookie must exist, match the `state` query parameter, and not be older than 10 minutes.
- The state row in `oidc_states` is single-use: refreshing/replaying a callback or opening an old callback URL after a newer login fails.
- Cookies may be blocked, expired, or on a different host/scheme; make sure the browser returns to the same host and that proxy headers preserve scheme.
- Starting a new login from the UI generates a fresh state and cookie.

### Login unexpectedly shows the “Bind local account” dialog

A Keycloak user resolved to a username that matches an existing **unlinked local account** with a password. This is intentional: TinyURL asks for the local password before binding, preventing a Keycloak account with a matching username from taking over a local account. Enter the local password to bind and sign in, or close the dialog to cancel; the pending request expires after 10 minutes. If it is not your action, close it and review Keycloak account access.

### `409 account is already linked to another keycloak account` or `keycloak account is already linked to another account`

Each local account can have at most one Keycloak subject and each subject can be linked to at most one account. Resolve the conflict with the CLI:

```bash
tinyurl user list
tinyurl user unlink <username>
tinyurl user link <username> <keycloak-subject>
```

### `400 cannot unlink keycloak-only account without a local password`

Accounts created automatically from a first-time Keycloak login have no password hash. Unlinking them would leave the account without any credential. Create/use a local account with a password and link Keycloak to it if you need to unlink later.

### Older OIDC states / pending records remain in the database

The cleanup worker deletes expired `oidc_states` and `pending_keycloak_links` hourly (and expired rows may be deleted opportunistically on access). If a process crashed, the first cleanup pass on next startup removes stale rows.

## Frontend and localization

### Old frontend assets are still served after updating the backend

The frontend is embedded at compile time. Rebuild `web/dist` and rebuild the Go binary (or Docker image). Clearing the browser cache/hard reloading can also help while testing.

### Wrong language or RTL layout

Locale is stored in `localStorage.locale`; the UI also detects `navigator.language` and falls back to `en`. Change it from the top-right selector or clear the stored key. Languages marked RTL (`ar`, `fa`, `ur`, `he`) set `dir="rtl"` on the document element.

## Getting more diagnostic information

```bash
# Run with info or debug logs
./tinyurl --log-level 4
./tinyurl --log-level 5 --log-file /tmp/tinyurl.log

# In Docker
docker logs -f tinyurl
docker exec tinyurl tinyurl user list
docker exec tinyurl tinyurl --version

# Verify basic HTTP behavior
curl -i http://localhost:8080/api/config
curl -i http://localhost:8080/<code>
```
