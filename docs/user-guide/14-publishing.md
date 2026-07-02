# Publishing

How your edits become live pages — and why those pages load so fast.

---

## Overview

Publishing is the step that converts your saved drafts into pages visitors can see. It runs in three layers, automatically selecting the right approach for each page:

```mermaid
graph TD
    A[Press Publish] --> B[Layer A: Static bake\nAll fully-static pages\nbaked to disk as .html files]
    A --> C[Layer B: Dynamic cache\nPages with loops, pagination\nserved from in-memory LRU]
    A --> D[Layer C: Holes\nPer-visitor parts\nlazy-loaded fragments]
    B --> E[Visitor served\na file — instant]
    C --> F[Visitor served\ncached render — fast]
    D --> G[Fragment fetched\nafter page load\n~668B runtime]
```

You don't configure this. The publisher detects which layer to use for each page automatically.

---

## The three-step publishing workflow

```mermaid
flowchart LR
    A[Edit on canvas\nor write content] --> B{Saved?}
    B -- No --> A
    B -- Yes --> C[Draft in database]
    C --> D[Press Publish]
    D --> E[Pages baked\nto static files]
    E --> F[Visitors see\nchanges immediately]
```

1. **Edit** — make changes in the visual editor or content workspace.
2. **Save** (⌘S) — persists your draft to the database. Not yet visible to visitors.
3. **Publish** — bakes pages to static HTML and makes them live.

**Drafts never leak.** Unpublished content is never visible to visitors, no matter how long it sits as a draft.

---

## Layer A — Static pages (fastest)

Fully static pages — no loops, no pagination, no per-visitor content — are baked to disk at publish time. The file is written to `uploads/published/current/<route>.html`.

When a visitor requests a static page:
1. The server checks for a baked `.html` file.
2. If found, it's served directly as a static file.
3. No database query. No render. Instant.

The swap is **atomic**: new files replace old files in a single operation, so visitors never see a partial update.

---

## Layer B — Dynamic pages (cached)

Pages with loops, pagination, or other dynamic content can't be baked to a single static file — they change based on the URL's query parameters. These pages are served from an **in-memory LRU cache**.

The cache key is `(urlPath, canonicalQuery)`. Only meaningful query parameters (like `?loop_abc_page=2` for pagination) form part of the key. Arbitrary query strings don't mint new cache entries.

The cache is **wiped wholesale on every publish**, so the next visitor after a publish gets a fresh render.

---

## Layer C — Dynamic holes (lazy-loaded)

Some nodes are "per-visitor" — their content changes based on who's requesting the page (e.g., showing a logged-in user's name, or displaying form state). For these nodes, the publisher emits a `<instatic-hole>` placeholder.

A tiny (~668 bytes) `IntersectionObserver` runtime on the published page lazy-fetches each hole's content from `/_instatic/hole/<nodeId>` when it scrolls into view.

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Browser->>Browser: Page loads (static file)
    Browser->>Browser: IntersectionObserver watches holes
    Browser->>Server: GET /_instatic/hole/<nodeId>
    Server->>Server: Renders just this fragment
    Server-->>Browser: Fragment HTML
    Browser->>Browser: Replaces placeholder
```

You don't mark nodes as dynamic holes manually. The publisher detects them automatically based on four rules:
1. The node accesses current-user data.
2. The node is inside a form with request-dependent state.
3. The node is a form message node.
4. The node is inside a paginated loop.

---

## What triggers a publish?

- Clicking the **Publish** button in the site editor toolbar.
- Publishing a content entry from the content workspace.
- Scheduled content reaching its publish date.
- A site-level setting change (e.g., updating the site name) triggers a republish of all pages.

Each publish generates a new **publish version**. The in-memory cache (Layer B) uses this version to invalidate stale entries — a page rendered before the latest publish is discarded.

---

## Published output: what it looks like

A published Instatic page is:

- **Semantic HTML** — proper use of `<article>`, `<section>`, `<nav>`, `<h1>–<h6>`, `<p>`, `<ul>`, etc.
- **Compact CSS** — one per-page `<link>` to a hashed CSS bundle. The bundle includes only the CSS for modules actually used on that page.
- **No framework runtime** — React, the editor, and the admin are not present on published pages.
- **No editor attributes** — no `data-editor-*` attributes or editor markup in the output.
- **No inline scripts** — unless you explicitly added a custom script file.

The CSS bundle is deduplicated: if a Container module is used 50 times on a page, its CSS is emitted once.

---

## The publish button

The **Publish** button is in the top toolbar of the Site workspace. Clicking it:

1. Locks the site briefly while baking (a few seconds for most sites).
2. Writes all static `.html` files to disk.
3. Wipes the Layer B cache.
4. Bumps the publish version.
5. Shows a success notification.

Publishing is fast. A typical site with 50 pages publishes in under 2 seconds.

---

## Previewing before publishing

To see what a page looks like without publishing:

- **Edit mode** in the visual editor shows a close approximation.
- **Live mode** (`[Live]` toggle in the editor toolbar) renders the page with real styles.
- **Content live mode** (in the content workspace) shows how a post looks in its template.

---

## Site transfer: export and import

You can export the entire site as a JSON bundle and import it on another Instatic instance. This is useful for:

- Moving from development to production.
- Backing up the content (separate from the database backup).
- Migrating between database engines.

**Export:** Settings → Transfer → Export → Download bundle.
**Import:** Settings → Transfer → Import → Upload bundle.

---

## What's next?

- **Deploy to production** → [Deployment](15-deployment.md)
- **Set up backups** → [Deployment → Backup and Restore](15-deployment.md#backup-and-restore)
- **Understand the site structure** → [Visual Editor](03-visual-editor.md)
