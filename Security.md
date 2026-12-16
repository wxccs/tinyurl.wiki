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
| Rate limiting | Login, registration, shorten, and OIDC endpoints have no built-in throttling; add request rate limits at the reverse proxy/WAF. |
| Input limits | Set request body size limits and timeouts in the proxy; the app sets a 10-second `ReadHeaderTimeout` but no body size limit. |
| Session policy | Choose a session TTL that fits your risk (`auth.session_ttl_hours`); users must re-authenticate after rotation/expiry. |
| Registration | Set `auth.allow_registration=false` for private deployments and create accounts with the CLI. |
| Keycloak | Use confidential clients, strong client secrets, HTTPS issuer URLs, exact redirect URI, and restrict who can authenticate in the realm. |
| Database | Use a dedicated least-privilege database user; back up regularly; protect backups because they contain password hashes and link data. |
| Logging | Monitor `level=error`/`warning` logs and anomalous 4xx patterns; avoid enabling high verbosity in production unless needed. |
| Dependencies | Keep Go, base images, Keycloak, and database versions patched; monitor release notes. |

## Known limitations

- No built-in rate limiting, account lockout, email verification, password reset, or self-service password change.
- No built-in multi-factor authentication; use Keycloak (or an upstream proxy) when MFA is required.
- No audit log of administrative actions (CLI changes are logged to process logs only).
- No built-in HTTPS listener; use a reverse proxy for TLS termination.
- SQLite is intended for single-instance deployments; multi-instance setups must share MySQL/PostgreSQL.

Next: **[Troubleshooting](Troubleshooting)**
