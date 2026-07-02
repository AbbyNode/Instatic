# Loops

Display a list of posts, products, team members, or any collection by repeating a layout over your data. Loops are the `base.loop` module.

---

## What is a loop?

A loop is a module that iterates over a **data source** and renders its child layouts once per item. It's how you build post listings, product grids, galleries, and any dynamic repeating content.

```mermaid
graph LR
    A[base.loop\nSource: Posts] --> B[Item 1\nCard variant]
    A --> C[Item 2\nCard variant]
    A --> D[Item 3\nFeatured variant]
    A --> E[Item 4\nCard variant]
    B & C & D & E --> F[Published HTML\nstatic grid]
```

---

## Adding a loop to a page

1. Open the page in the visual editor.
2. From the module picker, add a **Loop** module to the canvas.
3. In the properties panel, select a **Source** (e.g., "Posts", "Team Members").
4. Add one or more child variants inside the loop.

---

## Loop sources

Built-in loop sources:

| Source ID | Displays |
|---|---|
| `data.rows` | Any custom data table you've created |
| `site.pages` | Published pages |
| `site.media` | Uploaded media files |

Plugins can register additional sources (e.g., products from a commerce plugin, items from an external API).

### Selecting a source

In the loop's properties panel:

1. Choose the **Source** from the dropdown.
2. For `data.rows`, also choose the **Table** (e.g., "Team Members", "Posts").
3. Set **Filters** to limit items (e.g., only published entries, only entries in a category).
4. Set **Order by** to control the sort order.
5. Set **Limit** to cap the number of items shown (leave blank for all).

---

## Loop variants

A loop's children are **variants** — different layouts used on a round-robin basis as the loop iterates. The most common case is one variant (every item looks the same). You can add multiple variants for alternating layouts.

```mermaid
graph TD
    A[Loop: 6 items\nVariant A, Variant B] --> B[Item 1 → Variant A]
    A --> C[Item 2 → Variant B]
    A --> D[Item 3 → Variant A]
    A --> E[Item 4 → Variant B]
    A --> F[Item 5 → Variant A]
    A --> G[Item 6 → Variant B]
```

**Example use case:** An alternating list where every other item has the image on the left vs. the right.

### Adding a variant

In the Layers panel, right-click the loop node → **Add variant**. Name the variant (e.g., "Card", "Featured"). The loop will cycle through all variants in order.

---

## Binding fields inside a loop

Inside a loop variant, nodes can show data from the **current item** using dynamic bindings. Available fields depend on the source.

For a `data.rows` source with a "Team Members" table:

| Binding | Value |
|---|---|
| `currentEntry.name` | Member name |
| `currentEntry.role` | Member role/title |
| `currentEntry.photo` | Member photo |
| `currentEntry.bio` | Member bio |

To bind a field to a node property:
1. Select a node inside the loop variant (e.g., a Heading).
2. Click the **binding icon** next to the property.
3. Choose `currentEntry` and then the field.

---

## Pagination

For large collections, enable **pagination** in the loop's properties panel:

| Setting | Description |
|---|---|
| **Items per page** | How many items to show per page |
| **Pagination style** | Numbered pages, prev/next buttons, or load more |

Paginated loops generate `?loop_<id>_page=2` query parameters in the URL. The publisher detects paginated loops and treats them as dynamic content (served from the cache, not baked to static files).

---

## Using Visual Components as loop items

Instead of building the item layout inline inside the loop, you can use a Visual Component:

1. Create a Visual Component (e.g., `TeamCard` with `name`, `role`, `photo` params).
2. Inside the loop, add the `TeamCard` VC.
3. Bind each VC parameter to the matching loop field (`name` → `currentEntry.name`, etc.).

This keeps your loop items reusable and consistent.

---

## Example: Post listing

Here's how to build a grid of blog posts:

1. Create a new page (e.g., `/blog`).
2. Add a **Container** module for the grid layout.
3. Inside it, add a **Loop** module.
4. Set source: `data.rows` → table: `Posts`.
5. Add filters: `status = published`.
6. Add order: `publishedAt desc`.
7. Inside the loop, build a card variant:
   - Container (link wrapping the card)
   - Image (bound to `currentEntry.featuredMedia`)
   - Heading (bound to `currentEntry.title`)
   - Text (bound to `currentEntry.publishedAt`)
   - Text (bound to `currentEntry.excerpt`)
8. Style the card with your CSS classes.
9. Save and publish.

---

## Loop sources from plugins

Plugins can register custom loop sources that expose any data: products, events, external API responses. After installing a plugin that registers a source, it appears in the loop source dropdown automatically.

---

## What's next?

- **Build a navigation loop** → [Templates & Layouts](08-templates-and-layouts.md)
- **Display media in a gallery** → [Media](07-media.md)
- **Add a custom data source from a plugin** → [Plugins](12-plugins.md)
