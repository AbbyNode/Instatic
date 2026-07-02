# Templates & Layouts

Build a header and footer once, wrap every page with them. Templates are the mechanism for shared site chrome in Instatic.

---

## What is a template?

A template is a special page that **wraps** other content instead of standing alone. It contains a **Content Outlet** — a placeholder node where the wrapped page's content flows in at publish time.

```mermaid
graph TD
    A[Everywhere template\nHeader + Outlet + Footer] --> B[Composed page]
    C[Post template\nPost meta + Outlet] --> B
    D[Individual post content] --> B
    B --> E[publishPage pipeline]
    E --> F[Published HTML]
```

Templates are ordinary pages with a `template` flag turned on. They support everything a regular page supports: modules, Visual Components, design system classes, loops, and AI edits.

---

## Template targets

When you mark a page as a template, you choose what it wraps:

| Target | Wraps |
|---|---|
| **Everywhere** | Every page on the site |
| **Post type** | All entries in one or more post types (e.g., all "Posts") |
| **Not found (404)** | The 404 error page (acts as a standalone page, wrapped by the Everywhere template) |

```mermaid
graph LR
    A[Visitor requests /blog/my-post] --> B[Route resolution]
    B --> C{Everywhere template?}
    C -- Yes --> D[Outer frame:\nHeader + Footer]
    D --> E{Post template?}
    E -- Yes --> F[Inner frame:\nPost meta layout]
    F --> G[Content: post body]
    G --> H[Compose into one tree]
    H --> I[publishPage → HTML]
```

Multiple templates can target the same post type. The one with the **highest priority** wins. If two have equal priority, document order decides.

---

## Creating a template

### From an existing page

1. Open a page in the **Site workspace**.
2. In the **Page settings** panel (top-right), find the **Template** section.
3. Toggle **This page is a template** to On.
4. Choose the **Target**: Everywhere, one or more post types, or Not found.
5. Optionally set a **Priority** (higher = preferred when multiple templates match).

### From scratch

1. In the Site workspace left panel, right-click the page list.
2. Choose **New template page**.
3. Set the target as above.

---

## The Content Outlet

A template must contain exactly one **Content Outlet** node. The outlet is the placeholder where the wrapped content is inserted when a page is built.

```mermaid
graph LR
    A[Template tree:\n Header\n Outlet ← here\n Footer] --> B[Resolved page tree:\n Header\n &lt;post content&gt;\n Footer]
```

To add an outlet:
1. Open the template in the visual editor.
2. From the module picker, add **Content Outlet** where you want the content to appear.
3. You can only add one outlet — adding a second is blocked.

> **Tip:** Think of the outlet as `{children}` in a React component. The wrapped page's content replaces it.

---

## Everywhere template (global layout)

An **Everywhere** template wraps every page on the site. This is where your site-wide header and footer live.

**Typical structure:**

```
base.body
  ├── base.container  ← Header
  │     ├── base.image      (logo)
  │     └── base.loop       (navigation links)
  ├── base.outlet     ← Content flows in here
  └── base.container  ← Footer
        └── base.text       (copyright)
```

Pages and post entries don't need to include their own header or footer — the Everywhere template provides them.

---

## Post type template (per-collection layout)

A **Post type** template wraps all entries in one or more collections. Use it to add consistent metadata, featured images, or reading-time indicators around every post.

**Typical structure:**

```
base.body
  ├── base.container  ← Post header area
  │     ├── base.heading    (bound to currentEntry.title)
  │     ├── base.text       (bound to currentEntry.publishedAt)
  │     └── base.image      (bound to currentEntry.featuredMedia)
  ├── base.outlet     ← Post body flows in here
  └── base.container  ← Post footer / related posts
```

Inside a post template, **dynamic bindings** let you display data from the current entry:

| Binding | Resolves to |
|---|---|
| `currentEntry.title` | Post title |
| `currentEntry.body` | Post body content |
| `currentEntry.publishedAt` | Publication date |
| `currentEntry.featuredMedia` | Cover image |
| `currentEntry.<fieldName>` | Any custom field |

---

## Dynamic bindings

Dynamic bindings connect a node's property to a data source that's resolved at render time. Use them in templates to make nodes show per-entry or per-page data.

To bind a property:
1. Select a node (e.g., a Heading).
2. In the properties panel, click the **binding icon** next to the text property.
3. Choose a source: `currentEntry`, `site`, or `route`.
4. Choose a field from the source.

---

## Token interpolation

Inside text content, you can use `{token}` syntax to embed dynamic values inline:

```
Welcome to {site.name}!
Published on {currentEntry.publishedAt}.
```

Tokens are resolved by the publisher at render time. Available tokens depend on the render context.

---

## The 404 page

Create a "Not found" template to design your custom 404 page:

1. Create or pick a page.
2. Mark it as a template with target **Not found**.
3. Design it freely — no outlet is needed (it IS the content, not a wrapper).

The not-found page is still wrapped by your Everywhere template, so the header and footer appear automatically.

---

## Template priority

When multiple templates could match a request, priority decides which wins:

- Higher number = higher priority.
- Default priority is 0.
- At equal priority, the template created first wins.

Example: you have two "Posts" templates — one for featured posts (priority 10) and one for regular posts (priority 0). To display a featured post with the special template, you'd set its target to "Posts" with priority 10.

---

## What's next?

- **Create reusable components** → [Visual Components](09-visual-components.md)
- **Loop over posts in your template** → [Loops](10-loops.md)
- **Bind entry data to a node property** → this page, [Dynamic bindings](#dynamic-bindings)
