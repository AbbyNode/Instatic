# Dashboard & Navigation

Your home base in Instatic. Every workspace, tool, and action is reachable from here.

---

## The admin shell

After logging in you land at `/admin`. The shell has three zones:

```
┌─────────────────────────────────────────────────┐
│  ← Navigation rail (left sidebar)               │
│                                                  │
│  Icon  Dashboard                                 │
│  Icon  Site (visual editor)                      │
│  Icon  Content                                   │
│  Icon  Data                                      │
│  Icon  Media                                     │
│  Icon  Plugins                                   │
│  Icon  Settings                    [avatar]      │
└─────────────────────────────────────────────────┘
```

- **Navigation rail** — click an icon to switch workspaces. The active workspace is highlighted.
- **Top bar** — site name, publish button, and account menu.
- **Canvas area** — the workspace itself fills the rest of the screen.

---

## Workspaces

| Workspace | URL | What it's for |
|---|---|---|
| Dashboard | `/admin` | Site overview, stats, activity, widgets |
| Site | `/admin/site` | Visual editor for pages and components |
| Content | `/admin/content` | Write posts, manage collections |
| Data | `/admin/data` | Custom data tables, form submissions |
| Media | `/admin/media` | Upload and organize files |
| Plugins | `/admin/plugins` | Install and configure plugins |
| Settings | `/admin/settings` | Site config, users, AI, preferences |

---

## The Dashboard

The Dashboard is a customizable grid of widgets. Each widget shows a different aspect of your site.

```mermaid
graph LR
    A[Dashboard] --> B[Site Stats widget]
    A --> C[Recent Activity widget]
    A --> D[Quick Actions widget]
    A --> E[Plugin widgets]
    A --> F[Customize Mode]
    F -->|drag + resize| A
```

### Customize mode

Click **Customize** (top-right corner of the Dashboard) to enter customize mode. In this mode you can:

- **Drag** widgets to rearrange them on the 12-column grid.
- **Resize** widgets by dragging their resize handle.
- **Add** widgets from the widget picker.
- **Remove** widgets by clicking the × on each widget.

Your layout is saved per-user — other admins have their own arrangement.

---

## The ⌘K command palette (Spotlight)

Press **⌘K** (Mac) or **Ctrl+K** (Windows/Linux) anywhere in the admin to open the command palette. It gives you instant, keyboard-driven access to everything.

```mermaid
flowchart TD
    A[⌘K] --> B[Type to filter]
    B --> C[Navigate to page]
    B --> D[Jump to content entry]
    B --> E[Open settings]
    B --> F[Trigger actions\ne.g. publish, create page]
    B --> G[Search media]
```

### What Spotlight can do

- **Navigate** — type a page name to jump to it in the visual editor.
- **Search content** — type part of a post title to open it.
- **Run commands** — "publish site", "new page", "new post", "open settings".
- **Find media** — search uploaded files by name.
- **Find plugins** — jump to any installed plugin's admin page.

Spotlight learns from what you use most and surfaces it higher.

---

## Account and preferences

Click your **avatar** at the bottom of the navigation rail to access:

| Option | What it does |
|---|---|
| Profile | Change your display name and email |
| Change password | Update your login password |
| Two-factor auth | Enable/disable TOTP MFA |
| Editor preferences | Canvas zoom defaults, panel layout, theme |
| Sign out | End your session |

---

## Site-wide settings

Go to **Settings** (gear icon in the rail) for site-level config:

| Section | Covers |
|---|---|
| General | Site name, timezone, default language |
| Breakpoints | Viewport widths for the visual editor canvas |
| Users & Roles | Create users, assign roles, manage capabilities |
| AI | Provider credentials, default model |
| Plugins | (Also reachable from the Plugins workspace) |
| Audit Log | Full history of admin actions |
| Transfer | Export or import the whole site as a bundle |

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ⌘K / Ctrl+K | Open Spotlight |
| ⌘S / Ctrl+S | Save (in editor, content) |
| ⌘Z / Ctrl+Z | Undo (in visual editor) |
| ⌘⇧Z / Ctrl+Y | Redo (in visual editor) |
| Escape | Close panel or dialog |
| ? | Show shortcuts reference (in visual editor) |

---

## What's next?

- **Start building a page** → [Visual Editor](03-visual-editor.md)
- **Write your first post** → [Content Writing](04-content-writing.md)
- **Set up colors and fonts** → [Design System](05-design-system.md)
