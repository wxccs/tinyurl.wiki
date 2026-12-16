# Authentication & Accounts

TinyURL supports optional local accounts and optional Keycloak OIDC sign-in. Both can be used independently or together, and a local account can be linked to a Keycloak subject.

![Authentication and account linking flows](images/auth-flow.png)

## At a glance

| Feature | Configuration | Default |
|---|---|---|
| Require login to shorten | `auth.require_login_for_shorten` | `false` |
| Allow web self-registration | `auth.allow_registration` | `true` |
| Require verified email for local login | `auth.require_email_verification` | `false` |
| Failed attempts before lockout | `auth.max_login_attempts` | `5` (`0` disables) |
| Lockout duration | `auth.lockout_duration_minutes` | `15` minutes |
| Session lifetime | `auth.session_ttl_hours` | `168` hours |
| Keycloak OIDC login | `auth.keycloak.enabled` | `false` |
| Email delivery (SMTP) | `smtp.host` + `smtp.from` | disabled |

Even with `require_login_for_shorten=false`, visitors can sign in to manage links in **My Links**.

## Local accounts

### Registration rules

`POST /api/auth/register` (and the **Create account** tab in the UI) enforces:

- Registration must be enabled (`auth.allow_registration=true`); otherwise the endpoint returns `403 registration is disabled` and the UI hides registration controls (the top-right Register button is hidden until configuration confirms registration is allowed, and the Create account tab is omitted).
- Username: trimmed and lowercased, then matched against `^[A-Za-z0-9_.-]{3,32}$`.
- Password: at least 8 Unicode characters and at most 72 bytes (the bcrypt input limit).
- Email: optional by default, required when `auth.require_email_verification=true`. It is trimmed/lowercased, format-validated, and unique across accounts. Supplying an email requires SMTP to be configured; a localized verification email is sent with a single-use token.
- Language preference: the web UI sends its current locale as `language`; API clients without the field fall back to `Accept-Language` then `en`. The preference is stored in `users.language` and used for verification/reset emails; it can be changed later by the user.
- Duplicate usernames or emails are rejected with `400` (`username already exists` / `email already exists`).
- Passwords are hashed with bcrypt using the library default cost; plaintext passwords are never stored or logged.
- A successful registration creates a session and sets the session cookie, **unless** `auth.require_email_verification=true` and the email is unverified — then no session is issued until verification completes.

Administrators can create accounts even when registration is disabled:

```bash
tinyurl user add alice --password 'S3curePass!'
tinyurl user add bob   # prompts for the password on stdin
```

### Login rules

`POST /api/auth/login` normalizes the username the same way. Login failures return the same generic message (`invalid username or password`) for unknown users and wrong passwords; the server performs a dummy bcrypt comparison for unknown users to reduce timing differences. Banned accounts receive `403 account is banned` after password verification. When `auth.require_email_verification=true`, accounts with a non-empty unverified email receive `403 email verification required`; accounts without an email (legacy or CLI-created) still log in.

### Account lockout and login rate limiting

- Failed local password attempts increment `users.failed_login_attempts`. Reaching `auth.max_login_attempts` (default 5) resets the counter to 0, sets `users.locked_until = now + auth.lockout_duration_minutes` (default 15), and returns `429` with `Retry-After`. While locked, even the correct password returns `429`; after expiry, the next login clears the lock state. A successful login also clears both fields.
- Lockout state is stored in the database and shared across instances. Administrators can clear it with `tinyurl user unlock <username>` (or `tinyurl user passwd`); password reset and password change also clear it. Setting `auth.max_login_attempts: 0` disables lockout.
- Built-in in-memory rate limiting additionally caps login requests per IP (`rate_limit.login_per_minute`, default 10 per 60 s) and other sensitive endpoints; see **[Security](Security)** for defaults and `server.trusted_proxies` configuration.

### Sessions

Sessions are opaque random tokens managed server-side:

1. On login or registration, 32 random bytes are generated and hex-encoded into a 64-character token.
2. Only `SHA-256(token)` is stored in the `sessions` table, together with `user_id` and `expires_at = now + session_ttl_hours`.
3. The raw token is sent to the browser in a cookie:

| Attribute | Value |
|---|---|
| Name | `tinyurl_session` |
| Path | `/` |
| Max-Age | `auth.session_ttl_hours` (seconds) |
| HttpOnly | yes |
| SameSite | `Lax` |
| Secure | set when request TLS is present or `X-Forwarded-Proto: https` |

4. On each request, `OptionalAuth` looks up the hash of the cookie token, rejects/deletes expired sessions, loads the user, and rejects/deletes sessions belonging to banned users.
5. Logging in or registering deletes the previous session referenced by the existing cookie, then issues a new one.
6. Changing the password deletes **all** sessions for the user and issues a fresh cookie for the current browser; resetting a password deletes all sessions without auto-login.
7. `RequireAuth` blocks protected endpoints with `401 login required` when no valid user was resolved.

The cleanup worker also deletes expired sessions hourly. `POST /api/auth/logout` deletes the current session row and clears the cookie; it is idempotent and returns `200` even if already signed out.

### Banning accounts

`tinyurl user ban <username>`:

- sets `users.banned = true`;
- deletes all of that user's sessions in the same transaction;
- blocks future login and Keycloak login with `403`;
- causes redirects for links owned by the user to return `403` (`short url is unavailable`).

`tinyurl user unban <username>` clears the flag. Old sessions remain deleted, so the user must sign in again; links work again unless individually banned with `tinyurl url ban`.

## Email verification and account recovery

![Email verification, password reset, and password change flows](images/account-recovery.png)

### Email verification

1. Registration with an email creates a random token, stores its SHA-256 hash in `email_verification_tokens` with TTL `auth.email_verification_ttl_hours` (default 24 h), replaces any older tokens for the user, and sends a localized email containing `<public_url>/?verify_email=<token>`.
2. Opening the link loads the SPA, which calls `POST /api/auth/email/verify` with the token. On success the user's `email_verified` becomes `true` and all verification tokens are deleted. Tokens are single-use; invalid/expired/reused tokens return `400`.
3. `POST /api/auth/email/resend` issues a new token. When signed in it uses the stored email and returns specific errors (`email is not set`, `email already verified`); when unauthenticated it accepts `{email}`, validates format, and always returns a generic `200` to avoid account enumeration.
4. When `auth.require_email_verification=true`, an unverified non-empty email blocks local login with `403 email verification required`; existing/local accounts with no email are unaffected. The login dialog provides **Resend verification** when SMTP is enabled; signed-in unverified users also see a Resend verification button in the navigation.
5. SMTP must be configured (`smtp.host` and `smtp.from`); otherwise registration with an email and resend/forgot endpoints return `503 email service is not configured` and the UI hides email actions.

### Password reset (forgot password)

1. `POST /api/auth/password/forgot` validates the email format and always returns a generic `200` response, whether or not the address is registered.
2. If an active (non-banned) account matches, TinyURL replaces previous reset tokens with a new hashed token (TTL `auth.password_reset_ttl_minutes`, default 60 min) and emails `<public_url>/?reset_password=<token>` in the account's preferred language.
3. The SPA opens the reset dialog for `reset_password`; `POST /api/auth/password/reset` validates the new password, consumes the token atomically, updates the bcrypt hash, clears lockout state, deletes all sessions and remaining reset tokens, and returns success. The user then signs in with the new password.
4. Administrators can reset a local password directly for accounts without email or when SMTP is unavailable:

```bash
tinyurl user passwd alice --password 'NewS3curePass!'
```

### Self-service password change

Signed-in users with a local password see **Change Password** in the navigation (hidden for Keycloak-only accounts without a local password). `POST /api/auth/password/change` verifies the current password, validates the new password, updates the hash, clears lockout state, deletes all sessions, and issues a new session cookie for the current browser — signing out other devices. Non-local accounts receive `400 account has no local password`; administrators can set one with `tinyurl user passwd <username>` to enable local password login and unlinking later.

### Language preference and localized emails

- `users.language` stores one of the 31 supported locale codes; web registration captures the active UI locale, API registration falls back to `Accept-Language` → `en`, Keycloak provisioning uses the `locale` claim when present (fallback `en`), and CLI-created users default to `en`.
- Signed-in users can change the preference through the top-right language selector (which also calls `PUT /api/auth/preferences`) or the API directly. The UI switches to the account's preferred language after login/fetchMe.
- Verification and password reset emails are rendered in the recipient's stored preferred language using built-in templates for all 31 locales (`internal/i18n`), including RTL languages. Changing the language preference affects subsequent emails.

## Keycloak OIDC

TinyURL implements the OIDC **Authorization Code** flow using discovery, token exchange, and the userinfo endpoint. It does not accept ID tokens or access tokens from browsers and does not expose a bearer-token API.

### Keycloak client setup

1. Create (or reuse) a Keycloak realm, e.g. `tinyurl`. The issuer URL is `https://<keycloak-host>/realms/tinyurl`.
2. Create an OIDC client for TinyURL:
   - **Client ID**: e.g. `tinyurl`.
   - **Client authentication**: on (confidential client) if you configure a client secret.
   - **Standard flow**: enabled (Authorization Code). Implicit and direct access grants are not required.
   - **Valid redirect URIs**: `https://<your-tinyurl-host>/api/auth/keycloak/callback` (or the explicit value of `auth.keycloak.redirect_url`).
   - **Web origins**: not required for TinyURL's server-side flow (the browser is redirected, not calling Keycloak via XHR).
   - **Scopes**: `openid profile email` by default; TinyURL relies on `preferred_username` and/or `email` from userinfo to derive local usernames.
3. Configure TinyURL:

```yaml
auth:
  keycloak:
    enabled: true
    issuer: https://keycloak.example.com/realms/tinyurl
    client_id: tinyurl
    client_secret: replace-with-secret
    redirect_url: https://short.example.com/api/auth/keycloak/callback
    scopes: openid profile email
```

If `redirect_url` is empty, TinyURL derives it from the incoming request as `<scheme>://<Host>/api/auth/keycloak/callback`, using TLS or `X-Forwarded-Proto` for the scheme. Setting it explicitly is recommended behind proxies to avoid host header surprises.

### Discovery and state protection

- At the start of login/link, TinyURL fetches `{issuer}/.well-known/openid-configuration` and requires `authorization_endpoint`, `token_endpoint`, and `userinfo_endpoint`; the returned issuer must match the configured issuer (trailing slash normalized).
- A random state token is generated. Its SHA-256 is stored in `oidc_states` with a 10-minute expiry and (for linking) `user_id`. The raw state is also placed in the `tinyurl_kc_state` cookie scoped to `/api/auth/keycloak`.
- On callback, the query `state` must exactly match the cookie (constant-time comparison), and the state row is consumed atomically (single use) and must not be expired.
- The authorization code is exchanged server-side with `client_id`, `client_secret` (when set), and the redirect URI. Failed token exchanges return `500 failed to authenticate with keycloak`.
- `userinfo` is fetched with the access token; a missing `sub` fails authentication.

### Account resolution on login

After userinfo succeeds:

1. **Existing Keycloak account** — if a user row has `keycloak_subject = sub`, that user is signed in (banned accounts are rejected with `403`).
2. **Same-name local account** — TinyURL looks for an unlinked local account (`password_hash` non-empty and `keycloak_subject IS NULL`) whose normalized username matches the Keycloak username base:
   - base is `preferred_username`, or `email` if preferred username is empty/invalid;
   - normalized with the same rules as local usernames; if an email contains `@`, the part before `@` is tried.
   - If found, TinyURL does **not** log the user in immediately. It creates a `pending_keycloak_links` row (10-minute TTL), sets the `tinyurl_kc_pending` cookie, and redirects to `/?keycloak_bind=1`.
   - The UI asks for the local account password and calls `POST /api/auth/keycloak/bind`. A correct password links the subject, creates a session, and returns the user; a wrong password returns `401`.
3. **New account** — TinyURL provisions a local user with `keycloak_subject = sub` and no local password. The username is derived from `preferred_username`/email (trimmed, lowercased, validated, max 32 chars); if unavailable or conflicting, a deterministic suffix derived from the subject hash is appended (or `kc_<8 hex>` if no valid base exists). Concurrent callbacks for the same subject resolve to the same existing user.

### Manual linking and unlinking

A signed-in user can bind or unbind Keycloak from the home page (when Keycloak is enabled):

![Link Keycloak in navigation](images/home-keycloak-nav.png)

- **Link Keycloak** calls `GET /api/auth/keycloak/link`. The resulting OIDC state stores `user_id`; after Keycloak authentication, the callback binds `sub` to the currently logged-in account and redirects to `/`.
  - If the account is already linked to a different subject, or the subject is linked to another account, the request fails with `409` and the respective conflict message.
  - The currently logged-in user must match the state's `user_id` and must not be banned.
- **Unlink Keycloak** calls `POST /api/auth/keycloak/unlink` and clears `keycloak_subject`. Accounts created purely through Keycloak have no local password and cannot unlink themselves (`400 cannot unlink keycloak-only account without a local password`). Administrators can set a local password first with `tinyurl user passwd <username>`.
- Administrators can manage links and local credentials from the CLI:

```bash
tinyurl user link alice <keycloak-subject>
tinyurl user unlink alice
tinyurl user passwd alice --password 'NewS3curePass!'
tinyurl user unlock alice
tinyurl user list
```

### Same-name bind confirmation dialog

![Bind local account dialog](images/keycloak-bind.png)

The dialog states which local account already exists and asks for its password. If the user did not initiate the Keycloak sign-in, they can close the dialog; the pending request expires after 10 minutes and can also be discarded by the server cleanup worker.

## OIDC endpoint summary

| Endpoint | Auth required | Purpose |
|---|---|---|
| `GET /api/auth/keycloak/login` | no | Start login; 302 to Keycloak |
| `GET /api/auth/keycloak/callback` | no (state cookie + DB state) | Exchange code, resolve/provision/link, redirect `/` |
| `GET /api/auth/keycloak/link` | yes | Start linking current user; 302 to Keycloak |
| `GET /api/auth/keycloak/pending` | pending cookie | Return `{username}` awaiting bind confirmation |
| `POST /api/auth/keycloak/bind` | pending cookie + local password | Confirm same-name binding and sign in |
| `POST /api/auth/keycloak/unlink` | yes | Remove Keycloak subject from current account |

Keycloak is considered disabled when `auth.keycloak.enabled=false`; login/link/callback return `404 keycloak is not enabled`. Enabling it with an empty issuer or client ID returns `500 keycloak configuration is incomplete`.

## Local vs Keycloak identity matrix

| Account state | `password_hash` | `keycloak_subject` | Can log in locally? | Can log in via Keycloak? | Can unlink Keycloak? |
|---|---|---|---|---|---|
| Local only | set | `NULL` | yes | only after link/bind | n/a |
| Linked local | set | set | yes | yes | yes |
| Keycloak-only | empty | set | no | yes | no |

## Operational recommendations

- **TLS:** Always terminate HTTPS in front of TinyURL (or use TLS on the app) so `Secure` cookies are set. Ensure your proxy forwards `Host` and `X-Forwarded-Proto`.
- **Rate limiting & lockout:** Built-in per-IP limits cover shorten, login, register, password, and email endpoints; database-backed lockout stops distributed password guessing against a single username. Configure `server.trusted_proxies` correctly behind a reverse proxy and consider additional proxy/WAF throttling for multi-instance deployments.
- **Secrets:** Keep `auth.keycloak.client_secret` in environment variables or a protected config file; never commit it. Logs intentionally omit passwords, tokens, and secrets.
- **Admin CLI access:** `tinyurl user ...` and `tinyurl url ...` operate directly on the configured database; restrict shell/filesystem access accordingly.
- **Session expiry:** Lower `auth.session_ttl_hours` for stricter security; users must sign in again after expiry or after a ban.
- **Keycloak downtime:** Login/link endpoints call the provider discovery endpoint on each start and return `500` if unreachable; existing local sessions remain valid.

Next: **[CLI Reference](CLI-Reference)**
