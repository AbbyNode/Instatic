# Design System

Instatic ships with **Core Framework** built in — a design-token engine that powers your site's colors, typography, and spacing. Everything is data: change a token and every page that uses it updates.

---

## Overview

```mermaid
graph TD
    A[Design Tokens\ncolors · type · spacing] --> B[Core Framework\ngenerates utility classes]
    B --> C[framework.css\nbaked at publish time]
    A --> D[CSS Class Registry\nyour custom rules]
    D --> E[Attached to nodes\nin the editor]
    C --> F[Published pages]
    E --> F
```

The design system has two layers:

1. **Core Framework tokens** — the mathematical scales for color, type, and spacing, managed in Settings → Design.
2. **CSS Class Registry** — freeform CSS classes you write and attach to any node on the canvas.

---

## Core Framework tokens

Access the design token settings at **Settings → Design** (or via the Framework panel in the visual editor toolbar).

### Color tokens

```mermaid
graph LR
    A[Brand color\ne.g. #3B82F6] --> B[Core Framework]
    B --> C[--color-primary-100]
    B --> D[--color-primary-200]
    B --> E[--color-primary-500]
    B --> F[--color-primary-900]
    C & D & E & F --> G[Available as utility classes\ne.g. .bg-primary-500]
```

- **Define a base color** (e.g., your brand blue).
- Core Framework generates a full **shade scale** (100–900) from that base.
- Each shade is available as a CSS custom property and as a utility class.

You can define multiple named color tokens — primary, secondary, accent, neutral, and so on. Each gets its own shade scale.

### Typography scale

The type scale is **fluid and mathematical**. You define:

- **Base size** — the body text size.
- **Scale ratio** — how much each step grows (e.g. 1.25 = Major Third).
- **Fluid range** — the minimum and maximum viewport widths across which sizes interpolate.

The result is a set of named sizes (`text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl`, etc.) that scale with the viewport automatically, with no media queries required on individual elements.

### Spacing scale

The spacing scale works the same way as the type scale — a mathematical progression that generates consistent spacing values for margins, paddings, and gaps.

| Token | Example value | Usage |
|---|---|---|
| `--space-1` | 4px | Tight gaps |
| `--space-4` | 16px | Standard padding |
| `--space-8` | 32px | Section spacing |
| `--space-16` | 64px | Large section gaps |

Spacing tokens are available as utility classes: `.p-4`, `.mt-8`, `.gap-2`, etc.

---

## CSS Class Registry

The class registry is where you write the actual CSS rules that power your site's visual style. Each class is a named rule that you can attach to any node in the visual editor.

### Creating a class

1. Open the **Classes panel** (left sidebar in the visual editor, CSS tab).
2. Click **New class**.
3. Name the class (e.g., `card`, `hero-heading`, `nav-link`).
4. Write your CSS in the editor.

```css
/* Example: a card class */
.card {
  padding: var(--space-6);
  background: var(--color-neutral-50);
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
```

### Attaching a class to a node

1. Select a node on the canvas.
2. Open the **Styles** tab in the right panel.
3. Click **Add class** and search or browse for your class.
4. The class is applied immediately.

A node can have multiple classes. They're listed in the Styles tab and can be removed individually.

### Class scoping

Classes can be **global** (applied anywhere) or **scoped** to a specific context. Scoped classes use standard CSS selectors and are useful for descendant rules, pseudo-states, and media queries within a component.

---

## Breakpoint-specific styles

In the Styles tab, every style property has a **breakpoint toggle**. Setting a value at a narrow breakpoint **overrides** the wider-breakpoint value at that width.

```mermaid
graph LR
    A[Desktop: font-size 2rem] --> B{At 768px?}
    B -- Override set --> C[Tablet: font-size 1.5rem]
    B -- No override --> D[Inherits: 2rem]
```

Overrides are shown with a highlighted indicator so you can see which breakpoints have custom values.

---

## Inline styles

For one-off adjustments that don't belong in a reusable class, you can set **inline style overrides** directly on a node in the Styles tab. These are written to the node's `style=` attribute at publish time.

Inline styles apply at the current breakpoint only and are separate from the class registry.

---

## CSS custom properties (variables)

All Core Framework tokens are available as CSS custom properties. You can reference them in any class or inline style:

```css
.hero {
  background: var(--color-primary-500);
  color: var(--color-primary-50);
  padding: var(--space-16) var(--space-8);
  font-size: var(--text-xl);
}
```

This is how the design system stays consistent: change `--color-primary-500` in the token settings and every class that references it updates.

---

## Site files (custom CSS and JS)

For site-level stylesheets or scripts that go beyond the class registry, go to **Settings → Files**. Here you can:

- Upload or write a custom `.css` file that's included in every page.
- Upload or write a custom `.js` file that runs on every published page.
- Add external dependency scripts (from CDNs, etc.).

---

## Viewing what gets published

Everything in the design system — Core Framework tokens, utility classes, the class registry, and any site files — is compiled into a single per-site CSS bundle at publish time. Nothing from the editor is included in the published output. What visitors get is the minimum CSS needed to render your design.

---

## What's next?

- **Apply classes in the visual editor** → [Visual Editor](03-visual-editor.md)
- **Build a consistent layout** → [Templates & Layouts](08-templates-and-layouts.md)
- **Add design tokens from a plugin** → [Plugins](12-plugins.md)
