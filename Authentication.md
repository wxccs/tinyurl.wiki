# Authentication & Accounts

TinyURL supports optional local accounts and optional Keycloak OIDC sign-in. Both can be used independently or together, and a local account can be linked to a Keycloak subject.

![Authentication and account linking flows](images/auth-flow.png)

## At a glance

| Feature | Configuration | Default |
|---|---|---|
| Require login to shorten | `auth.require_login_for_shorten` | `false` |
| Allow web self-registration | `auth.allow_registration` | `true` |
| Session lifetime | `auth.session_ttl_hours` | `168` hours |
| Keycloak OIDC login | `auth.keycloak.enabled` | `false` |

Even with `require_login_for_shorten=false`, visitors can sign in to manage links in **My Links**.

## Local accounts

### Registration rules

`POST /api/auth/register` (and the **Create account** tab in the UI) enforces:

- Registration must be enabled (`auth.allow_registration=true`); otherwise the endpoint returns `403 registration is disabled` and the UI hides registration controls.
- Username: trimmed and lowercased, then matched against `^[A-Za-z0-9_.-]{3,32}$`.
- Password: at least 8 Unicode characters and at most 72 bytes (the bcrypt input limit).
- Duplicate usernames are rejected with `400 username already exists`.
- Passwords are hashed with bcrypt using the library default cost; plaintext passwords are never stored or logged.
- A successful registration immediately creates a session and sets the session cookie.

Administrators can create accounts even when registration is disabled:

```bash
tinyurl user add alice --password 'S3curePass!'
tinyurl user add bob   # prompts for the password on stdin
```

### Login rules

`POST /api/auth/login` normalizes the username the same way. Login failures return the same generic message (`invalid username or password`) for unknown users and wrong passwords; the server performs a dummy bcrypt comparison for unknown users to reduce timing differences. Banned accounts receive `403 account is banned` after password verification.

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
6. `RequireAuth` blocks protected endpoints with `401 login required` when no valid user was resolved.

The cleanup worker also deletes expired sessions hourly. `POST /api/auth/logout` deletes the current session row and clears the cookie; it is idempotent and returns `200` even if already signed out.

### Banning accounts

`tinyurl user ban <username>`:

- sets `users.banned = true`;
- deletes all of that user's sessions in the same transaction;
- blocks future login and Keycloak login with `403`;
- causes redirects for links owned by the user to return `403` (`short url is unavailable`).

`tinyurl user unban <username>` clears the flag. Old sessions remain deleted, so the user must sign in again; links work again unless individually banned with `tinyurl url ban`.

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
- **Unlink Keycloak** calls `POST /api/auth/keycloak/unlink` and clears `keycloak_subject`. Accounts created purely through Keycloak have no local password and cannot unlink themselves (`400 cannot unlink keycloak-only account without a local password`).
- Administrators can manage links from the CLI:

```bash
tinyurl user link alice <keycloak-subject>
tinyurl user unlink alice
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
- **Rate limiting:** Login and registration endpoints have no built-in rate limiting. Add throttling at the reverse proxy if the service is exposed to untrusted networks.
- **Secrets:** Keep `auth.keycloak.client_secret` in environment variables or a protected config file; never commit it. Logs intentionally omit passwords, tokens, and secrets.
- **Admin CLI access:** `tinyurl user ...` and `tinyurl url ...` operate directly on the configured database; restrict shell/filesystem access accordingly.
- **Session expiry:** Lower `auth.session_ttl_hours` for stricter security; users must sign in again after expiry or after a ban.
- **Keycloak downtime:** Login/link endpoints call the provider discovery endpoint on each start and return `500` if unreachable; existing local sessions remain valid.

Next: **[CLI Reference](CLI-Reference)**
