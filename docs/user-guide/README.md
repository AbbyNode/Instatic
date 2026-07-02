# Instatic User Guide

Everything you need to build, manage, and publish a site with Instatic — from first run to advanced workflows.

---

## What is Instatic?

Instatic is a self-hosted CMS with a built-in visual editor, a content engine, media management, forms, plugins, and an AI assistant — all in one server you run yourself. What it publishes is plain semantic HTML with compact CSS, with none of the editor machinery left behind on the page.

```mermaid
graph TD
    A[You own the server] --> B[Visual Editor]
    A --> C[Content Engine]
    A --> D[Media + Forms]
    A --> E[Plugin System]
    B --> F[Published Pages]
    C --> F
    D --> F
    F --> G[Clean HTML + CSS<br/>No framework runtime]
```

---

## How to use this guide

Start at **Getting Started** if you're setting Instatic up for the first time. Once you're running, follow the path that matches what you're doing:

| You want to… | Go to |
|---|---|
| Install and run Instatic | [Getting Started](01-getting-started.md) |
| Understand the admin interface | [Dashboard & Navigation](02-dashboard.md) |
| Build pages visually | [Visual Editor](03-visual-editor.md) |
| Write blog posts or content | [Content Writing](04-content-writing.md) |
| Set up colors, fonts, and spacing | [Design System](05-design-system.md) |
| Create data tables or build forms | [Data & Forms](06-data-and-forms.md) |
| Upload and manage images and files | [Media](07-media.md) |
| Create shared headers and footers | [Templates & Layouts](08-templates-and-layouts.md) |
| Build reusable components | [Visual Components](09-visual-components.md) |
| Display lists of posts or products | [Loops](10-loops.md) |
| Use the AI assistant | [AI Agent](11-ai-agent.md) |
| Install and manage plugins | [Plugins](12-plugins.md) |
| Manage users and permissions | [Access & Security](13-access-and-security.md) |
| Understand how publishing works | [Publishing](14-publishing.md) |
| Deploy to production | [Deployment](15-deployment.md) |

---

## Quick navigation

### Basics
1. [Getting Started](01-getting-started.md) — install, first run, create your site
2. [Dashboard & Navigation](02-dashboard.md) — the admin shell, workspaces, ⌘K palette
3. [Visual Editor](03-visual-editor.md) — modules, canvas, breakpoints, properties

### Building
4. [Content Writing](04-content-writing.md) — posts, pages, body editor, live mode
5. [Design System](05-design-system.md) — Core Framework, tokens, CSS classes
6. [Data & Forms](06-data-and-forms.md) — collections, custom tables, contact forms
7. [Media](07-media.md) — uploading, organizing, and using media

### Advanced
8. [Templates & Layouts](08-templates-and-layouts.md) — shared chrome, outlets, 404 page
9. [Visual Components](09-visual-components.md) — reusable components with parameters and slots
10. [Loops](10-loops.md) — repeating layouts over collections, posts, and media
11. [AI Agent](11-ai-agent.md) — building pages and writing CSS with an AI model
12. [Plugins](12-plugins.md) — installing, configuring, and managing plugins

### Operating
13. [Access & Security](13-access-and-security.md) — users, roles, capabilities, MFA
14. [Publishing](14-publishing.md) — how pages go live, static baking, performance
15. [Deployment](15-deployment.md) — Railway, Render, VPS, Docker Compose
