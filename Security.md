# Security

This page describes TinyURL's security design and recommended hardening for production deployments.

## Reporting a vulnerability

Please report suspected vulnerabilities privately to the maintainers (for example through GitHub's private vulnerability reporting / Security Advisories on `wxccs/tinyurl`) rather than opening a public issue with exploit details. Include the affected version, deployment mode, reproduction steps, and impact.

## Authentication and password handling

- **Password storage:** local passwords are hashed with bcrypt (`golang.org/x/crypto/bcrypt`, default cost). Plaintext passwords are never stored or logged.
- **Password policy:** minimum 8 Unicode characters, maximum 72 bytes (bcrypt input limit). Longer passwords are rejected rather than silently truncated.
- **Timing mitigation:** login for a non-existent username still performs a bcrypt comparison against a dummy hash, reducing username enumeration via timing.
- **Generic login errors:** wrong username and wrong password both return `401 invalid username or password`; banned accounts return `403` only after credential verification.
- **Username rules:** trimmed, lowercased, restricted to `[A-Za-z0-9_.-]{3,32}` to avoid confusing/ambiguous account identifiers.

### Rate limiting and account lockout

- **In-memory rate limiting** — a fixed-window limiter (`internal/ratelimit`) is applied per client IP (via Gin `ClientIP`) to sensitive endpoints:
  - `POST /api/shorten` — `rate_limit.shorten_per_minute` (default 60/min, window 60 s)
  - `POST /api/auth/login` and `GET /api/auth/keycloak/login` — `rate_limit.login_per_minute` (default 10/min)
  - `POST /api/auth/register` — `rate_limit.register_per_minute` (default 10/min)
  - password forgot/reset/change — `rate_limit.password_per_minute` (default 5/min)
  - email verify/resend — `rate_limit.email_per_minute` (default 5/min)
  - Exceeding a limit returns `429 Too Many Requests` with JSON `code: 8` and a `Retry-After` header. Limiter state is per process, so multi-instance deployments should combine it with shared/proxy throttling.
  - **Client IP trust:** by default the server sets Gin trusted proxies to none, so `X-Forwarded-For` is not trusted. Behind a reverse proxy, configure `server.trusted_proxies` (for example `["127.0.0.1"]`) and make the proxy set/overwrite `X-Forwarded-For` with the real client address; otherwise all traffic is keyed to the proxy address or can be spoofed.
- **Account lockout** — failed local logins are counted in `users.failed_login_attempts`; reaching `auth.max_login_attempts` (default 5) sets `users.locked_until = now + auth.lockout_duration_minutes` (default 15) and resets the counter. While locked, even a correct password returns `429` with `Retry-After`; after expiry, the next login attempt clears the lock state, and a successful login resets both fields. Lockout state is stored in the database so it is shared across instances. `tinyurl user unlock <username>` clears it manually; password reset and password change also clear it. Set `auth.max_login_attempts: 0` to disable lockout (rate limiting still applies). Note that lockout can be abused to deny access to a known username; the per-IP rate limit reduces this risk and administrators can unlock accounts.
- **Error privacy** — unknown usernames still perform a dummy bcrypt comparison and produce the same `401 invalid username or password` response as a wrong password; unknown-email password reset returns the same generic `200` response.

### Email verification and account recovery

- **Email verification:** registration accepts an optional (or required, when `auth.require_email_verification=true`) `email`. Uniqueness is enforced in the application. Verification tokens are 32 random bytes; only their SHA-256 hash is stored in `email_verification_tokens` with a configurable TTL (`auth.email_verification_ttl_hours`, default 24 h). Resend replaces earlier tokens. When `auth.require_email_verification=true`, local login is blocked for accounts with an unverified non-empty email; legacy/local accounts without email (including CLI-created accounts) remain unaffected. Keycloak-authenticated users are governed by Keycloak.
- **Token handling:** verification and password-reset tokens are high-entropy random values, sent only by email to the registered address, stored only as hashes, consumed atomically/single-use, and deleted on success or expiry by the cleanup worker. Tokens and passwords are never logged.
- **Password reset:** `POST /api/auth/password/forgot` validates the email format and returns a generic `200` regardless of whether an account exists; if an active account matches, a reset token is stored (`auth.password_reset_ttl_minutes`, default 60 min) and a localized email is sent. `POST /api/auth/password/reset` verifies the token, validates the new password, updates the bcrypt hash, clears lockout state, deletes **all** sessions for the user, and removes all reset tokens. Banned accounts can still reset their password but remain banned from login. `tinyurl user passwd <username>` provides an administrator fallback for accounts without email or when SMTP is unavailable.
- **SMTP configuration:** email delivery uses `smtp.*` settings with TLS 1.2+ for STARTTLS (default) or implicit TLS (`smtp.implicit_tls: true`, usually port 465). `smtp.password` is a secret; keep it in environment variables or a protected config file. When SMTP is not configured, endpoints that require email return `503 email service is not configured` and the UI hides email actions.
- **Localized emails:** verification and reset messages are rendered in the account's stored preferred language (`users.language`, default `en`). The language is captured from the UI locale at registration (or normalized `Accept-Language` for API clients; Keycloak `locale` is used when provisioning), can be changed by the signed-in user through `PUT /api/auth/preferences` or the language selector, and supports all 31 UI locales. CLI-created users default to `en`.
- **Self-service password change:** `POST /api/auth/password/change` requires a valid session and the current local password, validates the new password, updates the bcrypt hash, clears lockout state, deletes all sessions in a transaction, and issues a fresh session cookie. Keycloak-only accounts without a local password receive `400 account has no local password`; administrators can set one with `tinyurl user passwd` if linking/unlinking is needed.

## Sessions

- **Opaque tokens:** 32 random bytes from `crypto/rand`, hex-encoded (64 characters).
- **Hashed at rest:** only `SHA-256(token)` is stored in `sessions.token_hash`, so a database leak does not directly yield usable cookies.
- **Cookie attributes:** `tinyurl_session` is `HttpOnly`, `SameSite=Lax`, `Path=/`, and `Secure` whenever the request is HTTPS or carries `X-Forwarded-Proto: https`. Session TTL defaults to 168 hours and is configurable with `auth.session_ttl_hours`.
- **Lifecycle:** logging in deletes the previous session referenced by the cookie before issuing a new one; logout deletes the server-side session and clears the cookie; expired sessions are deleted on presentation and by the cleanup worker.
- **Ban enforcement:** banning a user deletes all their sessions in the same transaction and is re-checked when loading sessions and when redirecting links owned by that user.
- **CSRF posture:** cookie is `SameSite=Lax`, the API accepts JSON, and CORS does not allow credentials; there are no state-changing GET endpoints (except OIDC login/link initiation, which uses state protection). For stronger guarantees, deploy a CSRF token or strict `SameSite=Strict` via a reverse proxy policy if your threat model requires it.

## Keycloak OIDC hardening

- **Server-side Authorization Code flow:** the browser is redirected to Keycloak; the authorization code is exchanged server-side using `client_id` + `client_secret`; access tokens never reach the browser.
- **Discovery validation:** TinyURL fetches `{issuer}/.well-known/openid-configuration`, requires authorization, token, and userinfo endpoints, and rejects responses whose issuer does not match the configured issuer (trailing slash normalized).
- **State protection:** random state token stored as SHA-256 in `oidc_states` with 10-minute TTL, mirrored in `tinyurl_kc_state` cookie scoped to `/api/auth/keycloak`, compared in constant time, and consumed atomically (single use) on callback.
- **TLS to Keycloak:** the OIDC HTTP client uses Go's default transport (certificate verification enabled) with a 10-second timeout and caps response bodies at 1 MiB.
- **Account linking protection:**
  - Pending linking is scoped to the currently logged-in user (`state.user_id` must match the session user).
  - Same-name local accounts require the local password before automatic binding, via a short-lived `pending_keycloak_links` record and HttpOnly pending cookie.
  - Linking conflicts (subject already linked elsewhere, or account already linked to another subject) fail with `409`.
  - Keycloak-only accounts (no local password) cannot be unlinked, preventing accidental lockout and preserving a verifiable identity binding.
- **Redirect URI:** configure `auth.keycloak.redirect_url` explicitly in production instead of relying on request-derived host values.
- **Provider errors:** provider errors and state failures return generic `400` JSON messages; details are logged without secrets.

## Client and API hardening

- **URL validation:** shortened targets must be valid `http` or `https` URLs with a host. The server never fetches or previews target URLs, so there is no server-side request forgery (SSRF) surface from link creation. `javascript:`, `data:`, and other schemes are rejected.
- **Output encoding:** the Vue frontend relies on Vue's HTML escaping and Element Plus components; user-controlled URLs are rendered as text/attributes safely rather than `v-html`.
- **Open redirects:** the only redirect target is a stored, validated original URL. `GET /:code` redirects only to rows in the database.
- **Host header considerations:** generated `short_url` values and the default Keycloak callback derive scheme/host from the request (`Host` and `X-Forwarded-Proto`). Ensure your reverse proxy validates and normalizes `Host`, and configure an explicit `redirect_url` for Keycloak behind proxies.
- **CORS:** the server sends `Access-Control-Allow-Origin: *` with allowed methods and `Content-Type` header, and does **not** send `Access-Control-Allow-Credentials`. Cross-origin browsers cannot send authenticated cookie requests; it is intended for the same-origin SPA and simple API usage.
- **Errors:** error responses use generic messages for backend failures; detailed causes go to logs. Passwords, tokens, and client secrets are not logged.

## Secrets and configuration

- Treat `auth.keycloak.client_secret` and `database.password` as sensitive.
- Prefer `TU_*` environment variables injected by your orchestrator, or a `config.yaml` readable only by the service user (`chmod 600`). Viper does **not** expand `${VAR}` placeholders inside YAML — use real environment variables for secrets.
- The Docker image runs the binary as non-root `appuser`; keep it that way and mount data volumes with appropriate ownership.
- Protect admin CLI access: anyone who can run `tinyurl user ...`, `tinyurl url ...`, or `tinyurl delete` with access to the database/config can modify accounts and links.

## Operational hardening checklist

| Area | Recommendation |
|---|---|
| Transport | Only expose HTTPS; terminate TLS at a trusted proxy and forward `X-Forwarded-Proto: https` (or terminate TLS in-app via a tunnel/proxy). |
| Network | Bind the app to `127.0.0.1` behind a reverse proxy or to a private network; restrict database and Keycloak access to the app network. |
| Rate limiting | Built-in per-IP limits cover shorten, login, registration, password, and email endpoints; keep reverse-proxy/WAF limits for broader abuse protection and configure `server.trusted_proxies` correctly. |
| Input limits | Set request body size limits and timeouts in the proxy; the app sets a 10-second `ReadHeaderTimeout` but no body size limit. |
| Session policy | Choose a session TTL that fits your risk (`auth.session_ttl_hours`); users must re-authenticate after rotation/expiry. |
| Registration | Set `auth.allow_registration=false` for private deployments and create accounts with the CLI. |
| Keycloak | Use confidential clients, strong client secrets, HTTPS issuer URLs, exact redirect URI, and restrict who can authenticate in the realm. |
| Database | Use a dedicated least-privilege database user; back up regularly; protect backups because they contain password hashes and link data. |
| Logging | Monitor `level=error`/`warning` logs and anomalous 4xx patterns; avoid enabling high verbosity in production unless needed. |
| Dependencies | Keep Go, base images, Keycloak, and database versions patched; monitor release notes. |

## Known limitations

- No built-in multi-factor authentication; use Keycloak (or an upstream proxy) when MFA is required.
- No self-service email address change endpoint; contact an administrator or create a new account if an email must be changed.
- No audit log of administrative or account-security events beyond process logs (failed logins, lockouts, password changes/resets, email verification, and rate-limit rejections are logged via Logrus without secrets).
- No built-in HTTPS listener; use a reverse proxy for TLS termination.
- Rate-limit counters are in-memory per instance; use shared proxy/WAF throttling or sticky routing when strict multi-instance limits are required. Account lockout state is database-backed and shared.
- SQLite is intended for single-instance deployments; multi-instance setups must share MySQL/PostgreSQL.

Next: **[Troubleshooting](Troubleshooting)**
