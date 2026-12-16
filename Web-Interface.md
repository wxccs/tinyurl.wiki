# Web Interface

The Vue 3 single-page app is built into the Go binary and served from `/`. It uses Element Plus components and vue-i18n, talks only to same-origin `/api/*` endpoints, and requires no separate web server.

## Home page

![Home page](images/home.png)

The anonymous home page contains:

- **Top-left navigation** — `Login` and (only when configuration confirms `auth.allow_registration` is true) `Register`. The Register button and the dialog's Create account tab are hidden when registration is disabled or before `/api/config` has loaded.
- **Top-right language selector** — persisted in `localStorage` under `locale` and initially detected from `navigator.language` / `navigator.languages`.
- **Title and subtitle** — the heading is `page.title` from `/api/config`; the browser tab title is updated to the same value.
- **URL form** — a large URL input with the `Generate` button, plus an optional **Expires at** date-time picker (`expiresAtPlaceholder`). Past dates are disabled in the picker; leaving it empty creates a link that never expires.

## Generating a short URL

![Shortened URL result](images/home-shortened.png)

1. Enter a long `http://` or `https://` URL and optionally choose an expiration date/time.
2. Click **Generate** (or press Enter in the input).
3. On success, the **Short URL** result field appears below a divider with a `Copy` button. Clicking it copies the URL and briefly changes the label to `Copied!`.
4. When an expiration was selected, the result also shows `Expires at: <localized date/time>`.

Behavior details:

- Validation errors are shown as Element Plus toast messages (`Please enter a URL`, `Please enter a valid URL`).
- When `auth.require_login_for_shorten` is enabled and the visitor is not signed in, the app shows `Please sign in to create a short URL` and opens the sign-in dialog.
- The frontend sends `expires_at` as an ISO 8601 timestamp (`new Date(value).toISOString()`); API clients can alternatively send `expires_in` seconds.

## Sign in and registration

![Sign in dialog](images/auth-login.png)

Clicking **Login** opens a dialog with **Sign in** and **Create account** tabs (the second tab is hidden when registration is disabled). When SMTP is configured, the sign-in form also shows **Forgot password?** and **Resend verification** links; when Keycloak is enabled, a **Sign in with Keycloak** button appears below an `or` divider. The form validates that username and password are non-empty before calling the API. Lockout and rate-limit responses appear as error toasts (the API returns `Retry-After`); unverified-email accounts receive `email verification required`.

![Create account dialog](images/auth-register.png)

The register tab includes **Username**, **Email** (shown when SMTP is enabled or email verification is required), **Password**, and **Confirm password**. It checks password confirmation client-side and sends the current UI locale as the preferred language. The server enforces the real rules: username normalized to lowercase, 3–32 characters from letters, digits, underscore, dot or hyphen; password at least 8 characters and at most 72 bytes; email format/uniqueness when provided. When email verification is required, registration returns without signing in and the UI shows `Account created. Please check your email to verify your address before signing in.`; otherwise the dialog closes with `Account created` and the navigation switches to the signed-in state.

### Forgot password

![Forgot password dialog](images/forgot-password.png)

**Forgot password?** closes the sign-in dialog and opens the reset-request dialog. Submitting an email calls `POST /api/auth/password/forgot`; the response is intentionally generic to avoid revealing whether the address is registered. If SMTP is configured, a localized message is sent when an active account matches.

### Reset password from email link

![Reset password dialog](images/reset-password.png)

Opening a password reset link (`/?reset_password=<token>`) opens the reset dialog directly. After entering and confirming a new password, `POST /api/auth/password/reset` consumes the single-use token, invalidates all sessions, and the sign-in dialog opens for the new credentials. Invalid or expired links show an error toast.

### Resend verification email

![Resend verification dialog](images/resend-verification.png)

The **Resend verification** link in the sign-in dialog opens a dialog asking for the account email; `POST /api/auth/email/resend` always responds generically for unauthenticated callers. Signed-in users with an unverified email can resend directly from the navigation bar.

### Email verification link

Opening a verification link from an email (`/?verify_email=<token>`) calls `POST /api/auth/email/verify` automatically on page load, shows `Email verified successfully` (or an error for invalid/expired links), removes the token from the URL, and refreshes the current user state.

## Signed-in navigation

![Signed-in home page](images/home-logged-in.png)

After login the top-left navigation shows:

- the current **username**;
- **My Links** — opens the link management dialog;
- **Change Password** — opens the self-service password change dialog (shown only when the account has a local password; hidden for Keycloak-only accounts);
- **Resend verification** — shown when the account has an email that is not yet verified and SMTP is enabled;
- **Logout** — calls `POST /api/auth/logout` and clears the local user state;
- when Keycloak is enabled: **Link Keycloak** (if the account is not linked) or **Unlink Keycloak** (when linked and the account has a local password).

### Change password

![Change password dialog](images/change-password.png)

**Change Password** asks for the current password and a confirmed new password. On success the server updates the hash, clears lockout state, signs out all other sessions, and issues a fresh session cookie for the current browser; the dialog closes with `Password changed successfully`.

## My Links

![My Links dialog](images/my-links.png)

**My Links** calls `GET /api/urls` and renders a search field plus a table of the signed-in user's links, ordered by creation time descending. The search field filters rows client-side (case-insensitive) by short code, full short URL, or original URL, and displays `No matching links` when nothing matches.

| Column | Contents |
|---|---|
| Short URL | Clickable short **code** (e.g. `TS7R3yY`) whose `href` is the full short URL (`http://host/<code>`) |
| Original URL | Target URL (truncated with tooltip) |
| Expires at | Localized timestamp, or `Never` |
| Status | `Active` or `Banned` tag |
| Actions | `Edit` button (disabled for banned links) |

Expired links are omitted from the list by the API. If the session is no longer valid (`401`), the dialog closes and the sign-in dialog opens automatically.

### Editing a link

![Edit link dialog](images/edit-link.png)

Clicking **Edit** opens a nested dialog with:

- **Original URL** — must be a valid `http://` or `https://` URL;
- **Expires at** — optional date-time picker; clearing it and saving sends `expires_at: ""`, which removes the expiration.

Saving calls `PUT /api/urls/:code` with `original_url` and `expires_at`, then refreshes the table. Only the link owner can edit a link; other users receive `404` from the API to avoid revealing existence.

## Keycloak integration in the UI

When `auth.keycloak.enabled` is true, the server advertises `keycloak_enabled: true` in `/api/config`.

![Sign in dialog with Keycloak](images/auth-login-keycloak.png)

The sign-in dialog gains an `or` divider and a **Sign in with Keycloak** button that navigates to `/api/auth/keycloak/login`. You can also visit `/api/auth/keycloak/login` directly.

![Signed-in navigation with Link Keycloak](images/home-keycloak-nav.png)

A signed-in local account that is not yet linked shows **Link Keycloak**, which starts `/api/auth/keycloak/link`. If both local and Keycloak sign-in methods are linked, **Unlink Keycloak** is shown for accounts that still have a local password.

### Same-name binding confirmation

If a Keycloak login resolves to a username that matches an existing unlinked local account, the server redirects to `/?keycloak_bind=1`, sets a short-lived pending cookie, and the page opens this dialog:

![Bind local account dialog](images/keycloak-bind.png)

The user must enter the local account's password to confirm the binding and sign in. Closing the dialog clears the query parameter; the pending request expires after 10 minutes. See **[Authentication](Authentication)** for the complete conflict and provisioning rules.

## Languages and RTL

![Language selector menu](images/language-selector.png)

The UI ships with 31 locales loaded lazily:

`en`, `zh`, `zh-Hant`, `hi`, `es`, `fr`, `ar`, `pt`, `ru`, `ja`, `de`, `ko`, `vi`, `tr`, `it`, `th`, `pl`, `uk`, `ro`, `nl`, `hu`, `id`, `ms`, `sv`, `cs`, `bn`, `ta`, `fa`, `ur`, `el`, `he`.

- Locale resolution checks `localStorage.locale` first, then browser languages, with `zh-TW` / `zh-HK` / `zh-MO` mapping to `zh-Hant`, and falls back to `en`.
- Choosing a language updates `document.documentElement.lang` and `dir`; Arabic (`ar`), Persian (`fa`), Urdu (`ur`), and Hebrew (`he`) render right-to-left.
- The selector is filterable for quickly finding a language.
- When signed in, changing the language also calls `PUT /api/auth/preferences` to persist the account's preferred language (`users.language`), which is used for login auto-application in other browsers and for localized verification/password-reset emails. On login/fetchMe the UI applies the account's saved language if it differs from the current one.
- Web registration captures the active UI language as the new account's default preference; CLI-created users default to `en`.

![Chinese localized home page](images/home-zh.png)

## Mobile layout

![Mobile home page](images/mobile-home.png)

The layout is responsive: the navigation, language selector, title, URL input, and expiration picker wrap and scale down for narrow viewports. The same embedded build serves desktop and mobile without a separate asset pipeline.

## Filing footer

When `beian.miit` and/or `beian.mps` are configured, a centered footer appears at the bottom of the page with the MIIT logo/link (`beian.miit.gov.cn`) and the MPS badge/link (`beian.gov.cn`, using digits extracted from the filing string). With the default empty values, no footer is rendered.

Next: **[API Reference](API-Reference)**
