# API Reference

All API endpoints are served under `/api` on the same origin as the web app. Requests and responses use JSON (`Content-Type: application/json; charset=utf-8`).

## Response envelope

Every JSON endpoint returns:

```json
{
  "code": 0,
  "msg": "success",
  "data": {}
}
```

- `code` — application response code (integer, see table below).
- `msg` — human-readable message.
- `data` — payload or `null`.

### Application response codes

| Code | Name | Meaning |
|---:|---|---|
| `0` | `RESPONSE_OK` | Success |
| `1` | `RESPONSE_NOT_FOUND` | Resource not found / expired link |
| `2` | `RESPONSE_UNSUPPORT` | Unsupported operation (defined, reserved) |
| `3` | `RESPONSE_PARAMETERS_ERROR` | Invalid request parameters |
| `4` | `RESPONSE_DATABASE_ERROR` | Database error |
| `5` | `RESPONSE_BACKEND_ERROR` | Backend / generator / external error |
| `6` | `RESPONSE_UNAUTHORIZED` | Authentication required or invalid credentials |
| `7` | `RESPONSE_FORBIDDEN` | Registration disabled, banned account/link, unverified email required, conflict |
| `8` | `RESPONSE_TOO_MANY_REQUESTS` | Rate limit exceeded or account temporarily locked |

> Clients should check **both** the HTTP status code and `code`. Redirect errors such as `410` and `403` use JSON bodies with codes `1` and `7` respectively, and handler-level validation errors use HTTP `400` with code `3`.

## CORS

A global middleware adds:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

`OPTIONS` requests return `204 No Content`. No `Access-Control-Allow-Credentials` header is sent, so cross-origin cookie-authenticated requests are not supported; the bundled frontend uses same-origin requests.

## Rate limiting

Sensitive endpoints are protected by an in-memory per-IP fixed-window limiter (default 60-second window):

| Endpoint(s) | Config key | Default limit |
|---|---|---:|
| `POST /api/shorten` | `rate_limit.shorten_per_minute` | 60/min |
| `POST /api/auth/login`, `GET /api/auth/keycloak/login` | `rate_limit.login_per_minute` | 10/min |
| `POST /api/auth/register` | `rate_limit.register_per_minute` | 10/min |
| `POST /api/auth/password/forgot`, `/reset`, `/change` | `rate_limit.password_per_minute` | 5/min |
| `POST /api/auth/email/verify`, `/resend` | `rate_limit.email_per_minute` | 5/min |

When a limit is exceeded (or a local account is temporarily locked), the server returns:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
Content-Type: application/json; charset=utf-8

{"code":8,"msg":"too many requests, please try again later","data":null}
```

Failed local logins return `401` until `auth.max_login_attempts` is reached; the threshold attempt and subsequent attempts while locked return `429` with `Retry-After` and the same `code: 8` envelope. Counters are per process; see **[Security](Security)** for `server.trusted_proxies` guidance.

## Sessions and cookies

| Cookie | Path | Lifetime | Purpose |
|---|---|---|---|
| `tinyurl_session` | `/` | `auth.session_ttl_hours` (default 168 h) | Signed-in session token |
| `tinyurl_kc_state` | `/api/auth/keycloak` | 10 minutes | OIDC CSRF state (matches `state` query param) |
| `tinyurl_kc_pending` | `/api/auth/keycloak` | 10 minutes | Same-name Keycloak bind confirmation |

All three cookies are `HttpOnly`, `SameSite=Lax`, and set `Secure` when the request is HTTPS (`TLS` or `X-Forwarded-Proto: https`). Session tokens are 64-character hex strings; only their SHA-256 hashes are stored server-side. See **[Authentication](Authentication)**.

### User object

User objects returned by auth endpoints contain:

```json
{
  "id": 1,
  "username": "demo",
  "email": "demo@example.com",
  "email_verified": false,
  "language": "en",
  "banned": false,
  "created_at": "2026-12-16T04:51:10.998464641Z",
  "updated_at": "2026-12-16T04:51:10.998464641Z",
  "keycloak_linked": false,
  "has_password": true
}
```

`password_hash`, `keycloak_subject`, `failed_login_attempts`, and `locked_until` are never serialized. `keycloak_linked` and `has_password` are computed from those fields. `language` is the preferred UI/email locale (one of the 31 supported codes, default `en`).

---

## Public config

### `GET /api/config`

No authentication required. Returns settings used by the frontend and footer. `email_enabled` is true when SMTP host and sender are configured; the UI uses it to show email actions.

```bash
curl http://localhost:8080/api/config
```

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "title": "TinyURL - Short URL Generator",
    "beian": { "miit": "", "mps": "" },
    "require_login": false,
    "allow_registration": true,
    "require_email_verification": false,
    "email_enabled": false,
    "keycloak_enabled": false
  }
}
```

---

## Short links

### `POST /api/shorten`

Creates (or returns an existing) short URL. If `auth.require_login_for_shorten` is enabled, a valid session cookie is required.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | yes | Target URL; must parse as `http` or `https` with a host |
| `expires_in` | integer | no | Expiration in seconds. `0` = never expires; negative is rejected; max 100 years |
| `expires_at` | string | no | RFC3339 timestamp in the future |

`expires_in` and `expires_at` are mutually exclusive. Both are optional; omit both (or send `expires_in: 0`) for a link that never expires. When `shorturl.max_expire_hours` is greater than 0, the resulting expiration must not exceed that many hours from now.

**Behavior**

- The URL scheme must be `http` or `https`, with a non-empty host.
- If the submitted URL points to this service's own short link (matching request `Host`, exact base62 code length), the server resolves it to the existing link's target URL before generating a new link (expired own links are deleted; banned targets are not resolved).
- When no expiration is requested, the server first looks for a non-banned link with the same `original_url`, no expiration, and the same owner scope (the signed-in user's ID, or `user_id IS NULL` for anonymous requests). If found, it returns that existing link instead of creating a new one. Links with an expiration are never deduplicated.
- Otherwise a new code is generated and inserted; collisions are retried up to 5 times.

**Response — `200 OK`**

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "short_code": "KU9MTuc",
    "short_url": "http://localhost:8080/KU9MTuc",
    "original_url": "https://example.com/very/long/url",
    "expires_at": "2027-01-15T04:51:11.039626839Z"
  }
}
```

`expires_at` is `null` for links that never expire. `short_url` is built from the request scheme and `Host` header (`X-Forwarded-Proto` is honored for `https`).

**Example**

```bash
curl -X POST http://localhost:8080/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/very/long/url","expires_in":3600}'
```

**Errors**

| HTTP | `code` | Message / condition |
|---:|---:|---|
| `400` | `3` | `url is required` (missing/invalid JSON body) |
| `400` | `3` | `invalid url, must be http or https` |
| `400` | `3` | `expires_in and expires_at cannot both be specified` |
| `400` | `3` | `expires_in must not be negative` / `expires_in is too large` |
| `400` | `3` | `invalid expires_at, must be RFC3339` / `expires_at must be in the future` |
| `400` | `3` | `expiration exceeds maximum allowed duration of N hours` |
| `401` | `6` | `login required` (when login is required for shortening) |
| `429` | `8` | Rate limit exceeded (`Retry-After` header set) |
| `500` | `4` / `5` | Database error or failure to generate a unique code |

---

### `GET /:code`

Redirects a short code to its target URL.

**Success — `302 Found`**

```
Location: https://example.com/very/long/url
```

**Behavior and errors**

| HTTP | `code` | Body / condition |
|---:|---:|---|
| `400` | `3` | `{"code":3,"msg":"invalid short url","data":null}` — code is not base62 or length ≠ `shorturl.length` |
| `404` | `1` | `{"code":1,"msg":"short url not found","data":null}` |
| `410` | `1` | `{"code":1,"msg":"short url expired","data":null}` — expired link is deleted on access |
| `403` | `7` | `{"code":7,"msg":"short url is banned","data":null}` |
| `403` | `7` | `{"code":7,"msg":"short url is unavailable","data":null}` — owner account is banned |
| `500` | `4` | Database error |

![Short link lifecycle](images/link-lifecycle.png)

---

## Authentication (local accounts)

### `POST /api/auth/register`

Register a local account. A session is created immediately unless `auth.require_email_verification` is enabled and the email is pending verification.

**Request**

```json
{
  "username": "demo",
  "password": "demo12345",
  "email": "demo@example.com",
  "language": "zh"
}
```

Rules:

- Disabled when `auth.allow_registration` is `false` → `403` (`registration is disabled`).
- Rate limited (register scope, default 10/min per IP).
- Username is trimmed and lowercased; must match `^[A-Za-z0-9_.-]{3,32}$`.
- Password must be at least 8 Unicode characters and at most 72 bytes (bcrypt limit).
- Passwords are hashed with bcrypt (default cost).
- `email` is optional normally; it becomes required when `auth.require_email_verification` is `true`. Emails are trimmed/lowercased, format-validated, and unique across accounts.
- When an email is supplied, SMTP must be configured (`503 email service is not configured` otherwise); a verification token is stored and a localized verification email is sent. If `auth.require_email_verification=true`, the response is returned **without** a session cookie until the email is verified.
- `language` stores the preferred language (one of the 31 supported locale codes). If omitted, it is resolved from the `Accept-Language` header, falling back to `en`. The registration email uses this language.
- Duplicate usernames or emails return `400` (`username already exists` / `email already exists`).

**Response — `200 OK`**

Returns the user object (including `email_verified` and `language`). When a session is created, the `tinyurl_session` cookie is set.

```json
{
  "code": 0,
  "msg": "success",
  "data": { "id": 1, "username": "demo", "email": "demo@example.com", "email_verified": false, "language": "zh", "banned": false, "keycloak_linked": false, "has_password": true }
}
```

When `auth.require_email_verification=true`, registration returns `200` without setting a session cookie; the client should prompt the user to check email and verify before signing in.

### `POST /api/auth/login`

```bash
curl -i -c cookies.txt http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo","password":"demo12345"}'
```

- `400` code `3` — invalid body (`username and password are required`).
- `401` code `6` — `invalid username or password` (also used for non-existent users; the server performs a dummy bcrypt comparison to reduce timing differences). Each failed password attempt increments the account's failure counter.
- `403` code `7` — `account is banned`, or `email verification required` when `auth.require_email_verification=true` and the account has an unverified non-empty email.
- `429` code `8` — rate limit exceeded, or the account is locked due to failed attempts (`too many failed login attempts, try again later`); `Retry-After` is set in seconds. Reaching `auth.max_login_attempts` locks the account for `auth.lockout_duration_minutes`; counters and lockout timestamp are stored in the database.
- `200` code `0` — user object + new session cookie; any previous session cookie token is deleted, and failed-attempt/lockout state is cleared.

### `POST /api/auth/logout`

Deletes the session referenced by the current `tinyurl_session` cookie (if any) and clears the cookie. Always returns `200` with `data: null`.

### `GET /api/auth/me`

Requires a valid session (`RequireAuth`).

- `200` — current user object.
- `401` — `login required`.

### `POST /api/auth/email/verify`

Verify an email address using the token from the verification email link (`/?verify_email=<token>`).

**Request**

```json
{ "token": "..." }
```

- `400` code `3` — `token is required` or `invalid or expired verification token`.
- `403` code `7` — account is banned.
- `200` code `0` — marks `email_verified=true`, deletes all of the user's verification tokens, and returns the updated user object. Tokens are single-use; reusing one returns `400`.
- Rate limited by the email limiter.

### `POST /api/auth/email/resend`

Resend a verification email for an unverified address. Works both while signed in and unauthenticated.

**Request (required only when not signed in)**

```json
{ "email": "demo@example.com" }
```

- **Signed in:** uses the current user's stored email. Errors: `400` code `3` (`email is not set`, `email already verified`), `503` code `5` (`email service is not configured`), `500` on send failure.
- **Not signed in:** validates the email format (`400` on invalid), then always returns `200` with a generic message (`if an unverified account exists, a verification email has been sent`). If an active unverified account matches, its previous tokens are replaced and a new localized email is sent.
- Rate limited by the email limiter.

### `POST /api/auth/password/forgot`

Request a password reset email.

**Request**

```json
{ "email": "demo@example.com" }
```

- Validates email format (`400` code `3` on invalid).
- Returns `503` code `5` if SMTP is not configured.
- Always returns `200` code `0` with `if the email is registered, a password reset email has been sent` to prevent account enumeration. When an active (non-banned) account matches, a reset token (TTL `auth.password_reset_ttl_minutes`, default 60 min) replaces earlier tokens and a localized email with link `/?reset_password=<token>` is sent.
- Rate limited by the password limiter.

### `POST /api/auth/password/reset`

Complete a password reset.

**Request**

```json
{ "token": "...", "new_password": "newpassword123" }
```

- Validates the password policy (`400` code `3`).
- Consumes the reset token atomically (single-use, expiry checked); invalid/expired/reused tokens return `400` code `3` (`invalid or expired reset token`).
- On success: updates the bcrypt password hash, clears failed-login attempts and `locked_until`, deletes **all sessions** for the user, deletes remaining reset tokens, and returns `200` code `0`. The client should sign in again with the new password.
- Rate limited by the password limiter.

### `POST /api/auth/password/change`

Change the current signed-in user's local password. Requires a valid session.

**Request**

```json
{
  "current_password": "demo12345",
  "new_password": "newpassword123"
}
```

- `401` code `6` — not signed in, or `invalid current password`.
- `400` code `3` — missing fields, password policy violation, or `account has no local password` (Keycloak-only account).
- On success (`200` code `0`, returns updated user): updates the bcrypt hash, clears lockout state, deletes all sessions for the user, and creates a fresh session cookie for the current browser. Other devices are signed out.
- Rate limited by the password limiter.

### `PUT /api/auth/preferences`

Update the signed-in user's preferred language (used for email notifications and applied to the UI on login). Requires a valid session.

**Request**

```json
{ "language": "zh-Hant" }
```

- Language must be one of the 31 supported locale codes (`en`, `zh`, `zh-Hant`, `hi`, `es`, `fr`, `ar`, `pt`, `ru`, `ja`, `de`, `ko`, `vi`, `tr`, `it`, `th`, `pl`, `uk`, `ro`, `nl`, `hu`, `id`, `ms`, `sv`, `cs`, `bn`, `ta`, `fa`, `ur`, `el`, `he`); unsupported values return `400` code `3`.
- Returns `200` code `0` with the updated user object.
- Web registration captures the current UI locale; CLI-created users default to `en`.

---

## Authentication (Keycloak OIDC)

These endpoints are only functional when `auth.keycloak.enabled` is true. See **[Authentication](Authentication)** for the full state machine.

### `GET /api/auth/keycloak/login`

Starts the Authorization Code flow:

1. Fetches `{issuer}/.well-known/openid-configuration` and verifies the issuer matches.
2. Creates a random `state`, stores its SHA-256 in `oidc_states` (10-minute TTL), and sets the `tinyurl_kc_state` cookie.
3. Redirects (`302`) to the provider's authorization endpoint with `response_type=code`, `client_id`, `redirect_uri`, `scope`, and `state`.

Errors: `404` code `1` (`keycloak is not enabled`), `500` code `5` for discovery/config failures, `500` code `5` (`failed to start keycloak login`).

### `GET /api/auth/keycloak/callback`

Handles the redirect from Keycloak.

Query parameters: `code`, `state` (and `error` if the provider rejected the request).

Validation and processing:

1. The `state` query must match the `tinyurl_kc_state` cookie using constant-time comparison; the cookie is cleared.
2. The hashed state is consumed atomically from `oidc_states` (single-use, must not be expired).
3. `error` from the provider → `400` (`keycloak authentication failed`).
4. Missing `code` → `400` (`authorization code is required`).
5. Exchanges the code at the token endpoint, then calls `userinfo` with the access token and requires a non-empty `sub`.

Outcomes:

- **Link request** (`state.user_id` set): must have a logged-in user matching that ID; binds `sub` to the account, redirects `302` to `/`. Conflicts return `409` code `7`; missing user/state mismatch returns `401`/`400`.
- **Login request** (`state.user_id` empty):
  - Existing `keycloak_subject` match → checks ban status, creates session, redirects `/`.
  - Matching unlinked local account with a password → creates a `pending_keycloak_links` record (10 minutes), sets `tinyurl_kc_pending` cookie, redirects `/?keycloak_bind=1`.
  - No match → provisions a local user for the subject (email and `email_verified` from userinfo when available and unique; `locale` mapped to the stored language with `en` fallback), creates session, redirects `/`.

Common errors: `400` code `3` (`invalid state`), `401`/`403`/`409`, `500` code `5`/`4` for provider, configuration, or database failures.

### `GET /api/auth/keycloak/link`

Requires login. Same as login start, but stores the current user's ID in the OIDC state so the callback binds the Keycloak subject to that account. Returns `302` to Keycloak, `401` if not logged in, `404` if Keycloak is disabled.

### `GET /api/auth/keycloak/pending`

Returns the username waiting for same-name bind confirmation, identified by the `tinyurl_kc_pending` cookie.

```json
{ "code": 0, "msg": "success", "data": { "username": "demo" } }
```

Errors: `400` code `3` (`no pending keycloak link`) when the cookie is missing/expired/invalid.

### `POST /api/auth/keycloak/bind`

Confirms linking the pending Keycloak subject to an existing local account using the local password.

**Request**

```json
{ "password": "demo12345" }
```

**Behavior**

- Requires a valid pending record from the `tinyurl_kc_pending` cookie.
- `400` code `3` — `password is required`, `no pending keycloak link`, `pending keycloak link is invalid`.
- `403` code `7` — `account is banned`.
- `401` code `6` — `invalid password`.
- `409` code `7` — account already linked to another Keycloak account, or subject already linked to another account.
- `200` code `0` — binds the subject, deletes the pending record, clears the pending cookie, creates a session, and returns the user object.

### `POST /api/auth/keycloak/unlink`

Requires login. Clears `keycloak_subject` from the current account.

- `200` code `0` — returns updated user object (also succeeds if already unlinked).
- `400` code `3` — `cannot unlink keycloak-only account without a local password` (account has no local password).
- `403` code `7` — account is banned.

---

## User short links

Both endpoints require login.

### `GET /api/urls`

Returns the current user's non-expired links, ordered by creation time descending. Expired links are skipped in the response (the cleanup worker deletes them later).

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "urls": [
      {
        "short_code": "KU9MTuc",
        "short_url": "http://localhost:8080/KU9MTuc",
        "original_url": "https://example.com/documentation/getting-started?source=wiki",
        "expires_at": "2027-01-15T04:51:11.039626839Z",
        "banned": false,
        "created_at": "2026-12-16T04:51:11.039626839Z",
        "updated_at": "2026-12-16T04:51:11.039626839Z"
      }
    ]
  }
}
```

### `PUT /api/urls/:code`

Updates the target URL and/or expiration of a link owned by the current user.

**Request body**

| Field | Type | Description |
|---|---|---|
| `original_url` | string | Optional new target URL (must be valid `http`/`https`) |
| `expires_in` | integer | Optional new expiration in seconds; `0` clears expiration |
| `expires_at` | string | Optional RFC3339 expiration; `""` clears expiration; `null` or omitted leaves unchanged |

Rules:

- `expires_in` and `expires_at` cannot both be specified.
- At least one updatable field is required; otherwise `400` (`no fields to update`).
- The code is format-checked (base62, exact configured length).
- Ownership is enforced: a link owned by another user (or anonymous) returns `404` (`short url not found`) rather than `403`.
- A banned link returns `403` (`short url is banned`).
- An expired link is deleted and returns `410` (`short url expired`).
- Expiration is validated with the same future/max-hours rules as shortening.

**Response — `200 OK`**

Returns the updated managed link object (same fields as items in `GET /api/urls`).

```bash
curl -X PUT http://localhost:8080/api/urls/KU9MTuc \
  -b cookies.txt \
  -H 'Content-Type: application/json' \
  -d '{"original_url":"https://example.org/new-target","expires_at":""}'
```

---

## Static routes

| Route | Behavior |
|---|---|
| `GET /` | Serves embedded `web/dist/index.html` |
| `GET /assets/*` | Serves embedded Vite asset files (`JS`, `CSS`, images) |
| `GET /<dist-root-file>` | Serves non-directory files in the root of `web/dist/` (e.g. `favicon.svg`, `icons.svg`, `miit_logo.svg`, `police_badge.svg`) before `/:code` matching |
| `GET /:code` | Short-link redirect (registered after static files) |
| Other paths | `404` plain text `not found` (when the frontend filesystem is embedded) |

## `curl` quick reference

```bash
# Public config
curl http://localhost:8080/api/config

# Create a link (anonymous or with -b cookies.txt)
curl -X POST http://localhost:8080/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","expires_in":3600}'

# Register and log in
curl -c cookies.txt -X POST http://localhost:8080/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo","password":"demo12345"}'
curl -c cookies.txt -X POST http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo","password":"demo12345"}'

# Current user and links
curl -b cookies.txt http://localhost:8080/api/auth/me
curl -b cookies.txt http://localhost:8080/api/urls

# Edit a link
curl -b cookies.txt -X PUT http://localhost:8080/api/urls/<code> \
  -H 'Content-Type: application/json' \
  -d '{"original_url":"https://example.org"}'

# Request a password reset / reset password
curl -X POST http://localhost:8080/api/auth/password/forgot \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com"}'
curl -X POST http://localhost:8080/api/auth/password/reset \
  -H 'Content-Type: application/json' \
  -d '{"token":"<token>","new_password":"newpassword123"}'

# Change password while signed in
curl -b cookies.txt -X POST http://localhost:8080/api/auth/password/change \
  -H 'Content-Type: application/json' \
  -d '{"current_password":"demo12345","new_password":"newpassword123"}'

# Verify email / resend verification
curl -X POST http://localhost:8080/api/auth/email/verify \
  -H 'Content-Type: application/json' \
  -d '{"token":"<token>"}'
curl -X POST http://localhost:8080/api/auth/email/resend \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com"}'

# Update preferred language
curl -b cookies.txt -X PUT http://localhost:8080/api/auth/preferences \
  -H 'Content-Type: application/json' \
  -d '{"language":"zh"}'

# Logout
curl -b cookies.txt -X POST http://localhost:8080/api/auth/logout
```

Next: **[Authentication](Authentication)**
