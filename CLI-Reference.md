# CLI Reference

The `tinyurl` binary has two modes:

- **No subcommand** — starts the HTTP server.
- **Subcommands** — administer users and short links directly against the configured database.

All commands load configuration through the same pipeline as the server (`--config`, `TU_*` environment variables, `config.yaml`, defaults), so CLI commands operate on the same database the server uses. Run them with the same environment (for Docker: `docker exec tinyurl tinyurl ...`).

## Server invocation

```text
Usage:
  tinyurl [flags]
  tinyurl [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  delete      Delete a short URL by its code
  help        Help about any command
  url         Manage short URLs
  user        Manage user accounts

Flags:
  -c, --config string           config file (default is $HOME/.config/tinyurl/config.yaml)
  -h, --help[=true|false]       help for tinyurl
  -l, --listen-address string   server listen address (default "127.0.0.1")
  -p, --listen-port int         server listen port (default 8080)
      --log-file string         log file path (default empty, logs to stdout only)
      --log-level int           log level (0=Panic, 1=Fatal, 2=Error, 3=Warn, 4=Info, 5=Debug, 6=Trace) (default 3)
  -v, --version[=true|false]    version for tinyurl
```

- The server binds to `<listen-address>:<listen-port>` (default `127.0.0.1:8080`), embeds the frontend, runs migrations, starts the hourly cleanup worker, and shuts down gracefully on `SIGINT`/`SIGTERM` (HTTP shutdown timeout 5 s, then database close).
- Log level and log file are configured by `--log-level` / `--log-file`. Logs are text-formatted with timestamps; `--log-file` appends in addition to stdout.
- The `--listen-address` / `--listen-port` flags map to `server.host` / `server.port`, so they override environment variables and config file values.

### Version and help

```bash
tinyurl --version
tinyurl --help
tinyurl user --help
tinyurl url ban --help
```

`--version` / `-v` is registered by Cobra when `global.Version` is non-empty. Official builds inject version metadata via `-ldflags`; the custom template prints:

```text
tinyurl version information:
   Version:    v0.1.0
   Build Time:          2026-12-16T00:00:00Z
   Git Revision:        0234c3b...
   Go version:          go1.27.5
   OS/Arch:                     linux/amd64
```

> A plain `go build` without `-ldflags` leaves `Version` empty, so `--version` is not registered (`unknown flag: --version`). Build with the version injection command from [Installation](Installation) to enable it.

## User management

```bash
tinyurl user <command> [flags]
```

All username arguments are trimmed and lowercased before lookup/creation. Commands exit with status `1` and print an error to stderr on failure.

### `tinyurl user add <username> [--password <password>]`

Creates a local user account with a bcrypt password hash.

- Validates the normalized username (3–32 chars: letters, digits, `_`, `.`, `-`) and password (8+ characters, ≤ 72 bytes).
- Sets the created user's preferred language (`users.language`) to `en`.
- If `--password` is omitted, the command prompts `Password: ` on stderr and reads one line from stdin:

```bash
tinyurl user add alice --password 'S3curePass!'
# or
printf 'S3curePass!\n' | tinyurl user add alice
```

- Fails if the username already exists.
- Output:

```text
user 'alice' created successfully
```

> Passing a password on the command line can expose it in shell history and process listings. Prefer interactive stdin or pipe input in shared environments.

### `tinyurl user ban <username>`

Sets `banned=true` and deletes all sessions for that user in one transaction.

```text
user 'alice' banned successfully
```

Effect:

- Local and Keycloak login for the account is rejected with `403`.
- Existing session cookies no longer work.
- Links owned by the user return `403 short url is unavailable` on redirect.
- The user's links are not deleted; they become reachable again after unban unless individually banned.

### `tinyurl user unban <username>`

Clears `banned`:

```text
user 'alice' unbanned successfully
```

### `tinyurl user link <username> <keycloak-subject>`

Manually links a local account to a Keycloak subject (for example when provisioning before first OIDC login).

- Empty subject fails with `keycloak subject is required`.
- The account must not already be linked to a different subject (`account is already linked to another keycloak account`).
- The subject must not be linked to another account (`keycloak account is already linked to another account`).
- Linking the same subject again is a no-op success.

```text
user 'alice' linked to keycloak subject successfully
```

### `tinyurl user passwd <username> [--password <password>]`

Sets (or resets) a local password for an existing account, clears failed-login attempts and lockout state, and deletes all of the user's sessions in one transaction. Useful for password recovery without SMTP, accounts without an email address, or enabling local login/unlinking for a Keycloak-only account.

- Password is validated with the same policy as registration (8+ characters, ≤ 72 bytes); when `--password` is omitted it is read from stdin.
- Output:

```text
password for user 'alice' updated successfully
```

### `tinyurl user unlock <username>`

Clears `failed_login_attempts` and `locked_until` for the account without changing its password. Output:

```text
user 'alice' unlocked successfully
```

### `tinyurl user unlink <username>`

Clears the Keycloak subject from the account.

- If the account was created solely through Keycloak (no local password), unlinking is refused with `cannot unlink keycloak-only account without a local password`.
- Unlinking an account that is not linked is a no-op success.

```text
user 'alice' unlinked from keycloak successfully
```

### `tinyurl user list`

Prints users ordered by ID, one per line, tab-separated:

```text
1	alice	active	keycloak:linked
2	bob	banned	keycloak:-
3	carol	active	keycloak:-
```

Columns: `ID`, `username`, `active|banned|locked`, `keycloak:linked|-`. A user is reported as `locked` when `locked_until` is in the future (unless banned).

## Short URL management

```bash
tinyurl url <command> [flags]
```

### `tinyurl url ban <code>`

Marks the link as banned. Redirects for it return `403 short url is banned`.

```text
short code 'KUh3Tgy' banned successfully
```

### `tinyurl url unban <code>`

Clears the banned flag; redirects resume (`302`) unless expired or owned by a banned user.

```text
short code 'KUh3Tgy' unbanned successfully
```

### `tinyurl url owner <code> <username|->`

Changes the owner of a link.

- `username` is normalized and must exist.
- `-` (or an empty argument) clears ownership (`user_id = NULL`), making it anonymous.

```text
short code 'KU9MTuc' ownership changed to 'alice' successfully
short code 'KU9MTuc' ownership cleared successfully
```

Clearing ownership means the link no longer appears in any user's **My Links**; changing ownership moves it to the new owner's list and allows that owner to edit it. Ownership does not affect redirect behavior except for the banned-owner check.

### `tinyurl delete <code>`

Deletes a short URL row permanently.

```text
short code 'KU9MTuc' deleted successfully
```

- Missing codes fail with `short code '<code>' not found` and exit code `1`.
- Deleting a link makes `GET /:code` return `404`.

## Shell completion

Cobra's built-in `completion` command is available:

```bash
tinyurl completion bash > /etc/bash_completion.d/tinyurl
tinyurl completion zsh  > "${fpath[1]}/_tinyurl"
tinyurl completion fish > ~/.config/fish/completions/tinyurl.fish
```

## Exit codes

| Exit code | Meaning |
|---:|---|
| `0` | Success |
| `1` | Command error (invalid arguments, validation failure, database error, not found, unknown flag) |

## Operational examples

```bash
# List users inside a running container
docker exec tinyurl tinyurl user list

# Create an admin-owned account using an explicit config file
tinyurl --config /etc/tinyurl/config.yaml user add alice --password 'S3curePass!'

# Ban a link and verify via HTTP
tinyurl url ban KUh3Tgy
curl -i http://localhost:8080/KUh3Tgy   # 403

# Reset a password / unlock a locked account
tinyurl user passwd alice --password 'NewS3curePass!'
tinyurl user unlock alice

# Move a link to another user, then clear ownership
tinyurl url owner KU9MTuc alice
tinyurl url owner KU9MTuc -

# Delete a link
tinyurl delete KU9MTuc
```

Next: **[Deployment](Deployment)**
