# Installation

TinyURL ships as a single Go binary with the built Vue 3 frontend embedded, as a multi-architecture Docker image, and as prebuilt archives for five platforms.

## Prerequisites

| Use case | Requirements |
|---|---|
| Prebuilt binary | Linux, macOS, or Windows; no runtime dependencies (SQLite is pure Go) |
| Docker | Docker Engine 20+ and Docker Compose v2 (optional) |
| Build from source | Go (the module declares Go 1.26.10; official builds use 1.27.5) and Node.js 22+ |
| External database (optional) | MySQL or PostgreSQL reachable from the server |

## Prebuilt binaries

Every `v*` Git tag triggers a release that builds and uploads:

| Platform | Architecture | Archive |
|---|---|---|
| Linux | amd64, arm64 | `tinyurl-linux-amd64.tar.gz`, `tinyurl-linux-arm64.tar.gz` |
| macOS | amd64, arm64 | `tinyurl-darwin-amd64.tar.gz`, `tinyurl-darwin-arm64.tar.gz` |
| Windows | amd64 | `tinyurl-windows-amd64.zip` |

Download the matching archive from [GitHub Releases](https://github.com/wxccs/tinyurl/releases), extract it, and run the binary:

```bash
tar -xzf tinyurl-linux-amd64.tar.gz
./tinyurl --help
```

Release binaries are built with `CGO_ENABLED=0`, `-trimpath`, static linking flags, and version metadata injected via `-ldflags` (`global.Version`, `global.BuildTime`, `global.GitCommit`).

## Docker

### Pull the image

The CI pipeline publishes multi-arch images (`linux/amd64`, `linux/arm64`) to GitHub Container Registry:

```bash
docker pull ghcr.io/wxccs/tinyurl:latest
```

Tags include the full semantic version, `major.minor`, `major`, and `latest`.

### Run with SQLite

```bash
docker run -d --name tinyurl \
  -p 8080:8080 \
  -v tinyurl-data:/app/data \
  -e TU_SERVER_HOST=0.0.0.0 \
  -e TU_DATABASE_TYPE=sqlite \
  -e TU_DATABASE_PATH=/app/data/tinyurl.db \
  ghcr.io/wxccs/tinyurl:latest
```

> **Important:** the binary defaults to `127.0.0.1:8080`. Inside a container you must set `TU_SERVER_HOST=0.0.0.0` so the published port is reachable.

The image is based on `alpine:latest`, includes `ca-certificates` and `tzdata`, creates a non-root `appuser`, exposes port `8080`, and starts the binary as its entrypoint. Mount a writable volume at `/app/data` (or another path you configure) when using SQLite.

### Docker Compose

The repository includes a `docker-compose.yaml` that defaults to SQLite with a named volume and shows commented MySQL and PostgreSQL examples:

```yaml
services:
  tinyurl:
    image: ghcr.io/wxccs/tinyurl:latest
    build: .
    container_name: tinyurl
    ports:
      - "8080:8080"
    volumes:
      - tinyurl-data:/app/data
      # - ./config.yaml:/home/appuser/.config/tinyurl/config.yaml:ro
    environment:
      - TU_SERVER_HOST=0.0.0.0
      - TU_SERVER_PORT=8080
      - TU_DATABASE_TYPE=sqlite
      - TU_DATABASE_PATH=/app/data/tinyurl.db
      - TU_SHORTURL_LENGTH=7
      - TU_SHORTURL_NODE_ID=0
      - TU_LOG_LEVEL=4
      # MySQL example:
      # - TU_DATABASE_TYPE=mysql
      # - TU_DATABASE_HOST=mysql
      # - TU_DATABASE_PORT=3306
      # - TU_DATABASE_USER=tinyurl
      # - TU_DATABASE_PASSWORD=changeme
      # - TU_DATABASE_DBNAME=tinyurl
      # PostgreSQL example:
      # - TU_DATABASE_TYPE=postgres
      # - TU_DATABASE_HOST=postgres
      # - TU_DATABASE_PORT=5432
      # - TU_DATABASE_USER=tinyurl
      # - TU_DATABASE_PASSWORD=changeme
      # - TU_DATABASE_DBNAME=tinyurl
    restart: unless-stopped

volumes:
  tinyurl-data:
```

Start it with:

```bash
docker compose up -d
docker compose logs -f tinyurl
```

To mount a YAML config file, uncomment the commented volume and place it at `/home/appuser/.config/tinyurl/config.yaml` (the default search path for the `appuser` home directory). See **[Configuration](Configuration)** for all keys.

> **Logger flags in containers:** logger level and file are controlled by the `--log-level` and `--log-file` CLI flags. The `TU_LOG_LEVEL` entry shown in the repository's compose example is not read by the server's logger initialization; to raise verbosity, start the binary with `--log-level 4` (for example override the container command or pass the flag in your process supervisor).

### Build the image locally

```bash
docker build -t tinyurl:local .
```

The multi-stage `Dockerfile` runs `npm ci && npm run build` in `node:22-alpine`, compiles a static Go binary in `golang:1.27.5-alpine`, and copies it to `alpine:latest`. Build arguments inject release metadata:

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  --build-arg VERSION=v0.1.0 \
  --build-arg BUILD_TIME="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg SHA="$(git rev-parse HEAD)" \
  -t tinyurl:local .
```

## Build from source

### 1. Build the frontend

The Go binary embeds `web/dist` at compile time, so the frontend must be built first:

```bash
cd web
npm ci
npm run build
cd ..
```

The Vite build outputs to `web/dist/` (`index.html`, `assets/`, and root static files such as `favicon.svg`).

### 2. Build the Go binary

```bash
go build -trimpath -o tinyurl .
```

Without extra flags the binary runs normally, but version metadata stays empty and Cobra does not register `--version`. Inject version information for real builds:

```bash
go build -trimpath \
  -ldflags="-X 'github.com/wxccs/tinyurl/global.Version=v0.1.0' \
    -X 'github.com/wxccs/tinyurl/global.BuildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)' \
    -X 'github.com/wxccs/tinyurl/global.GitCommit=$(git rev-parse HEAD)'" \
  -o tinyurl .
```

### 3. Run

```bash
./tinyurl
```

or with a specific config file:

```bash
./tinyurl --config config.yaml
```

### Development mode

For frontend development, run the Vite dev server alongside the Go server:

```bash
# Terminal 1 — API server on :8080
go run .

# Terminal 2 — Vite dev server with /api proxied to localhost:8080
cd web && npm run dev
```

See **[Development](Development)** for details.

## Verify the installation

```bash
curl http://localhost:8080/api/config
```

A healthy server returns the JSON response envelope:

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "title": "TinyURL - Short URL Generator",
    "beian": { "miit": "", "mps": "" },
    "require_login": false,
    "allow_registration": true,
    "keycloak_enabled": false
  }
}
```

Create a quick test link and follow it:

```bash
curl -s -X POST http://localhost:8080/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
curl -I http://localhost:8080/<short_code>
```

## Upgrade notes

- **Database schema** is migrated automatically on startup (`AutoMigrate` for all seven tables). Back up SQLite files or external databases before upgrading.
- **SQLite** is a single file (default `data/tinyurl.db`). If you change `TU_DATABASE_PATH`, move the file or start with a fresh database.
- **Changing `shorturl.length`** affects new codes and redirect validation: existing codes whose length differs from the configured length will be rejected by `GET /:code`. Keep the value stable after deployment.
- **Multi-instance deployments** should use MySQL or PostgreSQL rather than SQLite, and assign distinct `shorturl.node_id` values (0–15) per instance.

Next: **[Configuration](Configuration)**
