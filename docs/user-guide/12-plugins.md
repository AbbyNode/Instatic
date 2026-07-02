# Plugins

Extend Instatic with new modules, loop sources, routes, admin pages, scheduled jobs, and more — all running in a secure sandbox.

---

## What is a plugin?

A plugin is a zip package with a `plugin.json` manifest. It runs inside a **QuickJS-WASM sandbox** — no filesystem, no environment variables, no network access unless the site owner explicitly grants it, one host at a time. This means a plugin cannot read your secrets or phone home without your permission.

```mermaid
graph TD
    A[Plugin .zip] --> B{Site owner installs}
    B --> C[Permission review]
    C -->|Approved| D[Plugin active\nin sandbox]
    C -->|Denied| E[Not installed]
    D --> F[HTTP routes]
    D --> G[Admin pages]
    D --> H[Loop sources]
    D --> I[Canvas modules]
    D --> J[Storage adapters]
    D --> K[Scheduled jobs]
```

---

## Installing a plugin

1. Go to **Plugins** in the navigation rail.
2. Click **Install plugin**.
3. Upload the plugin `.zip` file.
4. Review the **permission request** — the plugin declares what it needs access to.
5. Click **Approve and install** (or **Decline**).

### Permissions

When a plugin requests a permission, you see exactly what it needs:

| Permission | What it allows |
|---|---|
| `network.outbound` | Make HTTP requests (to listed hosts only) |
| `storage.read` | Read from the site's data tables |
| `storage.write` | Write to the site's data tables |
| `admin.routes` | Add pages to the admin |
| `public.routes` | Add public HTTP endpoints |
| `media.read` | Read uploaded media |
| `media.write` | Upload or modify media files |
| `cms.read` | Read CMS content |
| `cms.write` | Write CMS content |

A plugin only gets the permissions you approve. If a permission is denied, the plugin feature that requires it is disabled — not the whole plugin.

---

## Managing installed plugins

In the Plugins workspace, each installed plugin shows:

| Status | Description |
|---|---|
| **Active** | Plugin is running normally |
| **Inactive** | Plugin is installed but not enabled |
| **Needs update** | A newer version is available |
| **Error** | Plugin encountered a runtime error |

### Enabling / disabling

Click a plugin to open its detail page. Toggle **Active** to enable or disable it. Disabling a plugin stops its code from running but keeps its data.

### Configuring

If the plugin has settings (API keys, options, preferences), they appear on the plugin's detail page under **Settings**. Plugin settings can be encrypted if the plugin requests secret storage — they're stored using your `INSTATIC_SECRET_KEY`.

### Uninstalling

Click **Uninstall** on the plugin detail page. You're asked whether to also delete the plugin's data (rows it created in data tables). Choose based on whether you might reinstall later.

---

## Plugin-provided features

### Admin pages

A plugin can add its own pages to the admin. These appear in a sub-section of the Plugins workspace. For example, an analytics plugin might add a "/admin/plugins/my-analytics" page with charts.

### Canvas modules

A plugin can register new block types that appear in the module picker. After installing the plugin and enabling it, new modules show up under a "Plugin modules" section in the module picker.

### Loop sources

A plugin can register custom data sources that appear in the loop source dropdown. For example, a commerce plugin might expose a "Products" source, or an events plugin might expose an "Upcoming events" source.

### Public routes

A plugin can add public HTTP endpoints (e.g., `/my-plugin/webhook`). These are useful for receiving webhook payloads from external services.

### Scheduled jobs

A plugin can run recurring background tasks — fetching data from an external API, sending notification emails, cleaning up old rows, etc. The job schedule is set in the plugin manifest and displayed on the plugin detail page.

### Storage adapters

A plugin can replace the default local-disk media storage with cloud storage (S3, GCS, R2, etc.). After installing and configuring the adapter plugin, new uploads go to cloud storage.

---

## What plugins can and cannot do

### Can do
- Add routes, admin pages, and canvas blocks
- Read and write data tables (with `storage` permissions)
- Make HTTP requests to approved hosts
- Register loop sources, media adapters, scheduled jobs
- Inject `<script>` and `<link>` tags into published pages

### Cannot do
- Access the filesystem on the server
- Read environment variables
- Access other plugins' data directly
- Make network requests to unapproved hosts
- Run arbitrary code outside the QuickJS sandbox

---

## Writing your own plugin

If you want to build a plugin, start here:

1. Copy the template plugin at `examples/plugins/template/`.
2. Read the plugin system docs: [`docs/features/plugin-system.md`](../features/plugin-system.md).
3. Edit `plugin.json` to set your plugin's ID, name, version, and declared permissions.
4. Write your server entrypoint and/or canvas modules.
5. Build with `bun run build` inside your plugin directory.
6. Zip and install.

---

## What's next?

- **Use a plugin's loop source** → [Loops](10-loops.md)
- **Use plugin canvas modules** → [Visual Editor](03-visual-editor.md)
- **Grant plugin network access** → [Access & Security](13-access-and-security.md)
