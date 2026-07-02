# Visual Editor

Build, arrange, and style pages using a live canvas with real breakpoints. No code required — but everything you build is clean, semantic HTML.

---

## Overview

The visual editor lives at `/admin/site`. It has three panels:

```
┌────────────┬──────────────────────────────┬─────────────┐
│  Left      │                              │  Right      │
│  Panel     │        Canvas                │  Panel      │
│            │                              │             │
│  Pages     │  ← your page, live →         │  Properties │
│  Layers    │                              │  Styles     │
│  Classes   │  [mobile] [tablet] [desktop] │  Module     │
│  Components│                              │             │
└────────────┴──────────────────────────────┴─────────────┘
                         Toolbar (top)
```

- **Left panel** — navigate pages, inspect the layer tree, manage CSS classes, and browse Visual Components.
- **Canvas** — the live page you're editing. Drag-and-drop, click to select, type to edit.
- **Right panel** — properties of the selected node, CSS styles, and module-specific settings.
- **Toolbar** — publish, undo/redo, breakpoint selector, zoom, and view options.

---

## Breakpoints

A breakpoint is a named viewport width. You can edit multiple breakpoints side-by-side in the canvas.

```mermaid
graph LR
    A[Desktop breakpoint\n1440px] <-->|sync| B[Tablet breakpoint\n768px]
    B <-->|sync| C[Mobile breakpoint\n375px]
    A --> D[Published:\nno media query]
    B --> E[Published:\n@media max-width 768px]
    C --> F[Published:\n@media max-width 375px]
```

Each breakpoint frame shows independently in the canvas. Changes made to a node's properties at one breakpoint can **override** that node's defaults at that width — or inherit from the wider breakpoint.

**Adding a breakpoint:** Go to **Settings → Breakpoints** and add a new entry with a name and pixel width.

---

## Modules (building blocks)

Every element on a page is a **module** — a typed building block with a defined set of properties.

### Core modules

| Module | What it does |
|---|---|
| Container | A `<div>` — use it to group, lay out, and structure |
| Text | Inline/block text content |
| Heading | `<h1>` through `<h6>` |
| Image | A responsive `<img>` with alt text and srcset |
| Button | A styled `<a>` or `<button>` |
| Video | Embeds a video (local or URL) |
| List | `<ul>` or `<ol>` with list items |
| Link | Any inline or block anchor |
| SVG | Inline SVG with size controls |
| Divider | A horizontal rule `<hr>` |
| Loop | Repeats child layouts over a data source |
| Form | Semantic HTML form with CMS or custom submission |
| Content Outlet | Slot where template content is injected |

Plugins can add more modules. Installed plugin modules appear in the same picker.

### Adding a module to the page

1. **Open the module picker** — click the **+** button in the toolbar or press the shortcut shown in the editor.
2. **Browse or search** for the module you want.
3. **Drag** it onto the canvas, or **click** it to insert after the currently selected node.

You can also **drag a module** directly from the left panel's module list onto a specific location on the canvas.

---

## Selecting and editing nodes

Click any element on the canvas to select it. A selection ring appears around the element and the **right panel** shows its properties.

```mermaid
flowchart LR
    A[Click element] --> B[Node selected]
    B --> C[Right panel: Properties tab]
    B --> D[Right panel: Styles tab]
    B --> E[Right panel: Module tab]
    C --> F[Edit props e.g. text, href, alt]
    D --> G[Add/edit CSS classes]
    E --> H[Module-specific settings]
```

### Editing text

Double-click a text or heading node to enter **inline edit mode**. Type directly on the canvas. Press **Escape** to exit.

### Moving nodes

- **Drag** a node on the canvas to reposition it within its parent or to a new parent.
- Use the **Layers panel** (left panel, Layers tab) to drag nodes in the tree view — useful for deeply nested structures.

### Copying, duplicating, and deleting

Right-click any node (or select it and use the context menu in the Layers panel) to access:

- **Duplicate** — creates a copy directly below the selected node.
- **Copy / Paste** — copy a node and paste it elsewhere.
- **Delete** — removes the node. Undo with ⌘Z.
- **Wrap in container** — wraps the node in a new Container module.

---

## The Properties panel

When a node is selected, the right panel shows three tabs:

### Properties tab

Module-specific props. For a **Text** node: the text content. For an **Image** node: the `src`, `alt`, `width`, and `height`. Each module defines its own set of controls.

### Styles tab

Attach and detach CSS classes from the selected node. The classes are drawn from your site's class registry (see [Design System](05-design-system.md)).

You can also set **inline overrides** — style values that apply to this specific node instance only, at the current breakpoint.

### Module tab

Advanced options: locking a node (prevents accidental edits), hiding at specific breakpoints, and module-specific bulk options.

---

## The Layers panel

The Layers panel (left panel, first tab) shows the page tree as a collapsible list. Each row is a node.

- **Click** a row to select it on the canvas.
- **Drag** rows to reorder or re-parent nodes.
- **Right-click** a row for the full node context menu.
- The **eye icon** toggles node visibility at the current breakpoint.
- The **lock icon** prevents selection and editing on the canvas.

---

## The Classes panel

The Classes panel (left panel, CSS tab) lists all CSS classes you've defined for the site. From here you can:

- **Create** a new class and write its CSS rules.
- **Edit** an existing class in the CSS editor.
- **Delete** a class (and see which nodes use it).
- **Search** classes by name.

CSS classes are written in standard CSS. The editor gives you a CodeMirror-powered CSS editor with syntax highlighting.

---

## Undo / Redo

The editor keeps a full patch-based history of every change you make in the current session.

| Action | Shortcut |
|---|---|
| Undo | ⌘Z / Ctrl+Z |
| Redo | ⌘⇧Z / Ctrl+Y |

Undo/Redo applies to all mutations: adding nodes, editing props, moving nodes, changing styles. It does **not** persist across browser refreshes — save your work with the **Save** button before closing the tab.

---

## Saving and publishing

```mermaid
flowchart LR
    A[Edit on canvas] --> B[Save\n⌘S]
    B --> C[Changes stored\nin database]
    C --> D[Publish]
    D --> E[Pages baked\nto static files]
    E --> F[Visitors see\nthe new version]
```

- **Save** (⌘S or the Save button) — persists your draft. The site is not yet live.
- **Publish** (the Publish button in the toolbar) — bakes all pages to static HTML and makes them visible to visitors. See [Publishing](14-publishing.md) for how this works.

Unsaved changes are shown with a dot indicator on the Save button.

---

## Canvas display modes

The toolbar has a **Live/Edit** toggle:

- **Edit mode** — interactive canvas. Click to select, drag to move. Form inputs and buttons do not trigger browser behavior.
- **Live mode** — the full-size page at a single breakpoint, with real styles. Links and buttons work. Good for checking how the page actually looks.

---

## What's next?

- **Set up colors and fonts** → [Design System](05-design-system.md)
- **Create reusable components** → [Visual Components](09-visual-components.md)
- **Build a header/footer that wraps every page** → [Templates & Layouts](08-templates-and-layouts.md)
- **Let an AI build the page for you** → [AI Agent](11-ai-agent.md)
