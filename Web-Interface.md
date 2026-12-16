# Web Interface

The Vue 3 single-page app is built into the Go binary and served from `/`. It uses Element Plus components and vue-i18n, talks only to same-origin `/api/*` endpoints, and requires no separate web server.

## Home page

![Home page](images/home.png)

The anonymous home page contains:

- **Top-left navigation** — `Login` and (when `auth.allow_registration` is true) `Register`.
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

Clicking **Login** opens a dialog with two tabs: **Sign in** and **Create account** (hidden when registration is disabled). The form validates that username and password are non-empty before calling the API.

![Create account dialog](images/auth-register.png)

The register tab adds a **Confirm password** field and checks that both passwords match client-side. The server enforces the real rules: username normalized to lowercase, 3–32 characters from letters, digits, underscore, dot or hyphen; password at least 8 characters and at most 72 bytes.

On success the dialog closes, a toast (`Signed in successfully` / `Account created`) appears, and the navigation switches to the signed-in state.

## Signed-in navigation

![Signed-in home page](images/home-logged-in.png)

After login the top-left navigation shows:

- the current **username**;
- **My Links** — opens the link management dialog;
- **Logout** — calls `POST /api/auth/logout` and clears the local user state;
- when Keycloak is enabled: **Link Keycloak** (if the account is not linked) or **Unlink Keycloak** (when linked and the account has a local password).

## My Links

![My Links dialog](images/my-links.png)

**My Links** calls `GET /api/urls` and renders a table of the signed-in user's links, ordered by creation time descending:

| Column | Contents |
|---|---|
| Short URL | Clickable link to `/<code>` |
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

![Chinese localized home page](images/home-zh.png)

## Mobile layout

![Mobile home page](images/mobile-home.png)

The layout is responsive: the navigation, language selector, title, URL input, and expiration picker wrap and scale down for narrow viewports. The same embedded build serves desktop and mobile without a separate asset pipeline.

## Filing footer

When `beian.miit` and/or `beian.mps` are configured, a centered footer appears at the bottom of the page with the MIIT logo/link (`beian.miit.gov.cn`) and the MPS badge/link (`beian.gov.cn`, using digits extracted from the filing string). With the default empty values, no footer is rendered.

Next: **[API Reference](API-Reference)**
