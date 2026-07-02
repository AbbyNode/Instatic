# Deployment

Run Instatic in production. Options range from a one-click managed host to a fully self-hosted VPS.

---

## Quick decision guide

```mermaid
flowchart TD
    A[Start] --> B{Hands-on with servers?}
    B -- No --> C[Use Railway\nor Render]
    B -- Yes --> D{Multiple authors or\nhorizontal scale?}
    D -- No --> E[VPS with SQLite\nDocker Compose]
    D -- Yes --> F[VPS with Postgres\nDocker Compose]
    C --> G{Single site?}
    G -- Yes --> H[Railway SQLite template]
    G -- No --> I[Railway Postgres template]
```

---

## Option 1 — Railway (recommended for most)

Railway is the easiest path. One click, no terminal.

| Template | Database | When to use |
|---|---|---|
| [Railway SQLite →](https://railway.com/deploy/instatic-cms-sqlite) | SQLite | Single site, blog, portfolio, small business |
| [Railway Postgres →](https://railway.com/deploy/instatic-cms-postgres) | Postgres | Team of authors, managed DB backups, future horizontal scale |

**What Railway does automatically:**
- Generates and sets `INSTATIC_SECRET_KEY`
- Sets `PUBLIC_ORIGIN` from your Railway domain
- Attaches a persistent storage volume for media and (if SQLite) the database
- Sets up health checks

**Adding a custom domain on Railway:**
1. In your Railway project, go to Settings → Domains.
2. Add your domain.
3. Update the `PUBLIC_ORIGIN` environment variable to `https://yourdomain.com`.
4. Point your DNS to the Railway-provided value.

---

## Option 2 — Render

Render supports Instatic via Blueprint templates (similar to Railway).

| Template | Database |
|---|---|
| Render SQLite | SQLite |
| Render Postgres | Postgres |

Follow the Render-specific guide at [`docs/deployment/render.md`](../deployment/render.md).

`PUBLIC_ORIGIN` is auto-detected from `RENDER_EXTERNAL_URL` on Render.

---

## Option 3 — VPS with Docker Compose

For full control over your server. Works on any VPS (DigitalOcean, Linode, Hetzner, etc.) that runs Docker.

### Prerequisites

- A server with Docker and Docker Compose installed.
- A domain name pointing to the server's IP.

### Deploy with SQLite

```sh
# On your server
INSTATIC_IMAGE=ghcr.io/corebunch/instatic:latest \
  docker compose -f compose.prod.yml -f compose.sqlite.yml up -d
```

This starts the server on port 3001. Media and the SQLite database are stored in a Docker named volume.

### Deploy with Postgres

```sh
# On your server
INSTATIC_IMAGE=ghcr.io/corebunch/instatic:latest \
  docker compose -f compose.prod.yml up -d
```

This also starts a Postgres service. The database URL is configured automatically between the two containers.

### Add HTTPS with Caddy

```sh
# Includes an automatic TLS certificate from Let's Encrypt
INSTATIC_IMAGE=ghcr.io/corebunch/instatic:latest \
  docker compose -f compose.prod.yml -f compose.sqlite.yml -f compose.tls.yml up -d
```

Configure your domain in the `Caddyfile`. Full guide: [`docs/deployment/tls-caddy.md`](../deployment/tls-caddy.md).

---

## Required environment variables (production)

| Variable | Required | Description |
|---|---|---|
| `INSTATIC_SECRET_KEY` | **Yes** | 32-byte base64 key — generate with `bun run scripts/generate-secret-key.ts` |
| `PUBLIC_ORIGIN` | **Yes** | Your public domain(s) — e.g. `https://mysite.com` |
| `DATABASE_URL` | Depends | Postgres URL; omit for SQLite |
| `UPLOADS_DIR` | No | Path for media storage (defaults to `./uploads`) |
| `PORT` | No | HTTP listen port (defaults to 3001) |
| `TRUSTED_PROXY_CIDRS` | No | Comma-separated CIDRs of trusted reverse proxies (for real-IP attribution) |

**Critical:** Set `INSTATIC_SECRET_KEY` before adding AI provider credentials or enabling 2FA. Without it, saving secrets fails.

---

## Database choice

| URL format | Engine |
|---|---|
| `sqlite:/path/to/cms.db` | SQLite |
| `file:/path/to/cms.db` | SQLite |
| `/path/to/cms.db` | SQLite |
| `postgres://…` | Postgres |
| `postgresql://…` | Postgres |

**SQLite** is the default and the right choice for single-site installs. It's simpler, requires no database server, and performs well for any typical content site.

**Postgres** makes sense when you have multiple simultaneous authors, want managed database backups, or are running more than one app container.

---

## Persistent storage

Regardless of database engine, `UPLOADS_DIR` must be on persistent storage. It contains:

- Uploaded media files and generated variants
- Uploaded fonts
- Plugin packages
- Published static page files (`published/current/`)

On platforms with one volume, put both the SQLite file and uploads under the same mounted root:

```
/app/storage/
  ├── cms.db           ← SQLite database
  └── uploads/         ← set UPLOADS_DIR=/app/storage/uploads
```

---

## Backup and restore

> **Back up regularly.** A backup is your SQLite file (or Postgres dump) + your uploads directory.

### What to back up

| What | Where | How often |
|---|---|---|
| SQLite database | `UPLOADS_DIR/../cms.db` or wherever you set it | Daily |
| Postgres database | Managed by Postgres | Daily (managed service handles this) |
| Uploads directory | `UPLOADS_DIR` | Daily |

### SQLite backup (one-liner)

```sh
# Copy the database file while the server is running (SQLite WAL mode is safe)
cp /app/storage/cms.db /backups/cms-$(date +%Y%m%d).db
tar -czf /backups/uploads-$(date +%Y%m%d).tar.gz -C /app/storage uploads/
```

### Postgres backup

```sh
pg_dump $DATABASE_URL > /backups/cms-$(date +%Y%m%d).sql
```

### Restoring

1. Stop the Instatic server.
2. Replace the database file (SQLite) or restore the dump (Postgres).
3. Replace the uploads directory.
4. Start the server. Migrations run automatically — no manual SQL needed.

Full guide: [`docs/deployment/backup-restore.md`](../deployment/backup-restore.md).

---

## Upgrading Instatic

Migrations run automatically on server start. Upgrading is:

```sh
# Pull the new image
INSTATIC_IMAGE=ghcr.io/corebunch/instatic:latest \
  docker compose -f compose.prod.yml -f compose.sqlite.yml pull

# Restart with zero-downtime rolling update (if using Compose)
docker compose -f compose.prod.yml -f compose.sqlite.yml up -d
```

Database and uploads are untouched — they live on volumes that survive the container replacement.

**Always back up before upgrading.**

---

## Health check

The server exposes `GET /_instatic/health` which returns `200 OK` when the server is running. Use this for load balancer or monitoring health checks.

---

## What's next?

- **Set up users and access** → [Access & Security](13-access-and-security.md)
- **Back up your data** → [`docs/deployment/backup-restore.md`](../deployment/backup-restore.md)
- **Configure a custom domain on Railway** → [`docs/deployment/railway.md`](../deployment/railway.md)
