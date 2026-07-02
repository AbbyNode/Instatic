# Getting Started

Everything you need to go from zero to a running Instatic instance.

---

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| [Bun](https://bun.sh) | Latest | The only runtime requirement for local dev |
| Docker | Any recent | For production or Docker-based local dev |
| A terminal | — | All commands run in a shell |

For production you also need a server or a managed platform (Railway, Render, VPS). No database server is required by default — Instatic runs on SQLite out of the box.

---

## Option 1 — One-click deploy (fastest path to production)

The fastest way to get Instatic live is a Railway template. It generates secret keys, attaches a storage volume, and sets up health checks automatically. No terminal required.

| Platform | Database | Best for |
|---|---|---|
| [Railway SQLite →](https://railway.com/deploy/instatic-cms-sqlite) | SQLite file | Single site, blog, portfolio |
| [Railway Postgres →](https://railway.com/deploy/instatic-cms-postgres) | Postgres | Multiple authors, managed backups |

After deploying, visit your Railway URL. The first visit shows the **Setup Wizard** — follow it to create your site and owner account.

---

## Option 2 — Local development

You need Bun. Nothing else. The dev server uses SQLite so there are no extra services to start.

```sh
git clone https://github.com/corebunch/instatic.git
cd instatic
bun install
bun run dev
```

Open `http://localhost:5173`. The first visit launches the Setup Wizard.

> **Production preview locally:** `bun run start` builds the admin and serves it from the Bun server at `http://localhost:3001/admin`.

---

## Option 3 — Docker (self-hosted)

Run the pre-built image with Docker Compose:

```sh
INSTATIC_IMAGE=ghcr.io/corebunch/instatic:latest \
  docker compose -f compose.prod.yml -f compose.sqlite.yml up -d
```

This starts the server on port 3001. See [Deployment](15-deployment.md) for platform-specific guides.

---

## The Setup Wizard

The first time you open Instatic you are greeted by the Setup Wizard. It takes about two minutes.

```mermaid
flowchart LR
    A[Visit /admin] --> B{First run?}
    B -- Yes --> C[Setup Wizard]
    B -- No --> D[Login]
    C --> E[Name your site]
    E --> F[Create owner account\nemail + password]
    F --> G[Admin dashboard]
    D --> G
```

### Steps

1. **Name your site** — the site name appears in the browser tab, SEO metadata, and the admin header.
2. **Create your owner account** — enter your email and a strong password. This account has full access to everything.
3. **Done** — you land on the Admin Dashboard.

> **Save your credentials.** The owner account is the only account on a fresh install. There is no "forgot password" self-service — an admin must reset it. Store your password somewhere safe.

---

## Environment variables

All runtime configuration is set via environment variables. The most important ones:

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | No (defaults to SQLite) | `sqlite:/path/to/cms.db` or `postgres://…` |
| `UPLOADS_DIR` | No (defaults to `./uploads`) | Where media, fonts, plugins, and published pages are stored |
| `INSTATIC_SECRET_KEY` | **Yes in production** | 32-byte base64 key for encrypting AI credentials and MFA seeds |
| `PUBLIC_ORIGIN` | Yes in production | Your public domain, e.g. `https://mysite.com` — required for CSRF |
| `PORT` | No (defaults to 3001) | HTTP port the server listens on |

Generate a secret key before adding AI provider credentials or enabling MFA:

```sh
bun run scripts/generate-secret-key.ts
```

Copy the output and set it as `INSTATIC_SECRET_KEY`.

A full example `.env` is at `.env.example` in the repo root.

---

## Upgrading

Instatic runs database migrations automatically on every boot. When a new release is available:

1. Pull the new Docker image (or `git pull` + `bun install` for source installs).
2. Restart the server.
3. Migrations run on startup. Your database and uploaded files are untouched.

**Backups before upgrading** are strongly recommended. See [Deployment → Backup and Restore](15-deployment.md#backup-and-restore).

---

## What's next?

- **Explore the admin** → [Dashboard & Navigation](02-dashboard.md)
- **Start building a page** → [Visual Editor](03-visual-editor.md)
- **Set up production hosting** → [Deployment](15-deployment.md)
