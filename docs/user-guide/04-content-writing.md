# Content Writing

Write blog posts, landing-page copy, news articles, and any other long-form content. The Content workspace lives at `/admin/content`.

---

## Overview

The Content workspace is a focused writing environment. It has three zones:

```
┌───────────────┬────────────────────────────┬──────────────┐
│  Left panel   │                            │  Right panel │
│               │       Document canvas      │  (settings)  │
│  Collections  │                            │              │
│  ─────────    │  Title                     │  Status      │
│  ▾ Posts      │  ───────────────────────── │  Slug        │
│    My Post    │  Body content here...      │  Author      │
│    Draft      │                            │  SEO title   │
│  ▾ News       │  [Write] [Live]            │  SEO desc    │
│    Article    │                            │  Cover image │
└───────────────┴────────────────────────────┴──────────────┘
```

- **Left panel** — collections (post types) and their entries. Context menus for CRUD operations.
- **Document canvas** — the title and body editor. Toggle between Write mode and Live mode.
- **Right panel** — per-entry settings (status, slug, SEO, featured media). Collapses when no entry is selected.

---

## Collections

A collection is a group of related entries — for example "Posts", "News", "Case Studies". The four built-in system collections are:

| Collection | Description |
|---|---|
| Posts | Default blog posts |
| Pages | Site pages (also editable in the visual editor) |
| Components | Visual Components (edit in Site workspace) |
| Layouts | Layout templates |

You can create your own collections with **New Collection** in the left panel.

```mermaid
flowchart TD
    A[Create Collection] --> B{Choose type}
    B --> C[Post Type\n editorial workflow\n title + body + fields]
    B --> D[Data Table\n row-based\n structured data only]
    C --> E[Appears in Content workspace]
    D --> F[Appears in Data workspace]
```

---

## Creating an entry

1. In the left panel, select a collection.
2. Click **New entry** (or press **N**).
3. Type the title in the title field.
4. Write the body in the editor below.
5. **Save** with ⌘S.

---

## The body editor

The body editor is a rich-text document surface powered by ProseMirror. It stores your content as Markdown.

### Supported formatting

| Format | How to enter |
|---|---|
| **Bold** | Select text → click B, or `⌘B` |
| *Italic* | Select text → click I, or `⌘I` |
| `Inline code` | Select text → click code button |
| ~~Strikethrough~~ | Select text → click strikethrough button |
| [Link](url) | Select text → click link button → paste URL |
| ## Heading | Type `## ` at the start of a line |
| ### Subheading | Type `### ` at the start of a line |
| Bullet list | Type `- ` at the start of a line |
| Numbered list | Type `1. ` at the start of a line |
| Block quote | Type `> ` at the start of a line |
| Code block | Type triple backticks ` ``` ` |
| Horizontal rule | Type `---` on its own line |
| Table | Use the / menu |

### The bubble menu

Select any text to reveal the **bubble menu** — a floating toolbar with bold, italic, code, strikethrough, and link buttons.

### The slash menu

Type `/` on a new line to open the **slash command menu**. It inserts block elements:

- Heading (H2, H3, H4)
- Bullet list, Numbered list
- Block quote
- Code block
- Horizontal rule
- Table
- Media (image or video)
- Data token (a dynamic value from your content)

---

## Entry status and publishing

```mermaid
stateDiagram-v2
    [*] --> Draft : Create entry
    Draft --> Published : Publish
    Published --> Draft : Convert to draft
    Draft --> Scheduled : Set future date
    Scheduled --> Published : Publish date arrives
    Published --> [*] : Delete
```

| Status | Meaning |
|---|---|
| **Draft** | Not visible to site visitors |
| **Published** | Live on the site |
| **Scheduled** | Will auto-publish at a future date/time |

Change the status using the **Status** selector in the right panel, or right-click the entry in the left panel.

### Publishing a single entry vs. publishing the site

- **Changing entry status to Published** saves the change in the database.
- **Publishing the site** (the Publish button in the top toolbar) bakes all published entries into static HTML files and makes them visible to visitors.

You need to do both: mark the entry as Published, then press Publish.

---

## Entry settings (right panel)

| Setting | Description |
|---|---|
| **Status** | Draft / Published / Scheduled |
| **Slug** | The URL path for this entry (auto-generated from title) |
| **Author** | Assigned author (admins with `canEditAnyContent` can reassign) |
| **Collection** | Move the entry to a different collection |
| **SEO title** | Custom `<title>` tag for this entry (defaults to the entry title) |
| **SEO description** | Meta description |
| **Featured media** | Cover image shown in loops and social previews |

---

## Live mode

Switch the body canvas to **Live mode** using the toggle above the editor. In Live mode:

- The entry renders inside its real template with actual site styles.
- You can click and edit text inline.
- The design, typography, and layout are exactly what visitors see.

Switch back to **Write mode** for a distraction-free writing surface.

---

## Organizing entries

Right-click any entry in the left panel for a context menu:

| Action | Description |
|---|---|
| Rename | Edit the entry title |
| Duplicate | Create a copy (as draft) |
| Move to collection | Move entry to another collection |
| Convert to draft | Unpublish without deleting |
| Delete | Permanently remove the entry |

Entries are ordered by creation date by default. Use the search box at the top of the left panel to filter by title.

---

## Data tokens

Data tokens let you reference dynamic values from your content inside the body editor. Insert one with the slash menu → **Data token**.

A token looks like `{source.field}` — for example, `{currentEntry.title}` or `{site.name}`. The publisher resolves these at render time.

---

## What's next?

- **Set up a template to wrap your posts** → [Templates & Layouts](08-templates-and-layouts.md)
- **Add custom fields to your collection** → [Data & Forms](06-data-and-forms.md)
- **Display a list of posts on a page** → [Loops](10-loops.md)
