# Data & Forms

Custom data collections, form submissions, and structured data tables — all in one place.

---

## Overview

Instatic stores all content — pages, posts, custom tables, form submissions — in a single universal store called `data_tables` and `data_rows`. The **Data workspace** at `/admin/data` is the UI for working with raw structured data.

```mermaid
graph TD
    A[Data workspace] --> B[System tables\nposts · pages · components · layouts]
    A --> C[Custom data tables\nyour schemas]
    A --> D[Form submission tables\nautocreated from forms]
    B & C & D --> E[data_rows\nthe universal store]
```

---

## The Data workspace

The Data workspace has two areas:

- **Left panel** — list of all data tables, with type indicators.
- **Main canvas** — the DataGrid for the selected table, plus field management tools.

### Table types

| Type | Created by | Best for |
|---|---|---|
| **Post type** | Settings → New collection | Blog posts, articles, news, structured entries with a body |
| **Data table** | Data workspace → New table | Products, testimonials, FAQs, team members, form submissions |
| **System** | Built-in | pages, posts, components, layouts — cannot be renamed or deleted |

---

## Creating a custom data table

1. In the Data workspace, click **New table**.
2. Give the table a name (e.g., "Team Members").
3. The table is created with a single default field.
4. Add fields by clicking **Add field** and choosing a field type.

### Field types

| Type | Stores | Example use |
|---|---|---|
| `text` | Short string | Name, title, tagline |
| `textarea` | Long string | Bio, description |
| `number` | Integer or decimal | Price, quantity, rating |
| `boolean` | true/false | Featured, published, active |
| `date` | Date string | Event date, published date |
| `select` | Enum value | Status, category, tag |
| `url` | URL string | Website, profile link |
| `email` | Email address | Contact email |
| `image` | Media reference | Profile photo, product image |
| `relation` | Row reference | Author → user, category → row |

---

## Working with rows (DataGrid)

The DataGrid shows all rows in the selected table. Features:

- **Search** — filter rows by any text field.
- **Sort** — click a column header to sort ascending or descending.
- **Filter** — add column-specific filters (contains, equals, before/after for dates, etc.).
- **Bulk operations** — select multiple rows with the checkbox column, then:
  - Bulk publish / draft (for post types)
  - Bulk delete
  - Bulk export
- **Inline edit** — click a cell to edit it in place.
- **Add row** — the **+** button or keyboard shortcut adds a new empty row.
- **Export** — export the table to CSV.

---

## Post type vs. data table

The difference between a **post type** and a **data table** is the editorial workflow:

| Feature | Post type | Data table |
|---|---|---|
| Title + body editor | ✓ | ✗ |
| Draft / Published / Scheduled status | ✓ | ✗ |
| Appears in Content workspace | ✓ | ✗ |
| Appears in Data workspace | ✓ | ✓ |
| Can be a loop source | ✓ | ✓ |
| Can receive form submissions | ✗ | ✓ |

---

## CMS-native forms

Build a form in the visual editor and have its submissions land in your own data table — no third-party form service required.

### How it works

```mermaid
sequenceDiagram
    participant Visitor
    participant PublicPage
    participant InstaticServer
    participant DataTable

    Visitor->>PublicPage: Loads page
    PublicPage->>InstaticServer: GET /_instatic/form/challenge
    InstaticServer-->>PublicPage: Short-lived token
    Visitor->>PublicPage: Fills form + submits
    PublicPage->>InstaticServer: POST /_instatic/form/submit\n(values + token)
    InstaticServer->>DataTable: Validates + creates row
    InstaticServer-->>PublicPage: Success/error response
    PublicPage->>Visitor: Shows form message
```

### Building a form in the visual editor

1. Open a page in the visual editor.
2. From the module picker, choose **Form** (or use a preset: Contact form, Newsletter form).
3. Set the form **Mode** to **CMS** in the properties panel.
4. Select a **Target table** — the data table where submissions will be stored.
5. Add form controls inside the form: **Label**, **Input**, **Textarea**, **Select**, **Submit button**.
6. For each input, bind it to a field in the target table using the **Field** property.

### Using a form preset

Presets are pre-built form layouts. The module picker has:

- **Contact form** — name, email, message fields + submit button.
- **Newsletter form** — email field + subscribe button.

After inserting a preset you can add, remove, or change any field.

### Auto-creating a table from a form

If you've built a form but haven't created the target table yet:

1. Select the `base.form` node.
2. In the Form Settings panel (right panel), click **Create table from this form**.
3. Review the auto-inferred fields (name, type, required).
4. Edit the table name and click **Create**.

Instatic reads your form controls and creates matching table fields.

### Viewing submissions

Go to the **Data workspace** and select the table that receives submissions. All rows are form submissions. You can:

- View individual submissions in the DataGrid.
- Export all submissions to CSV.
- Filter and sort by any field.
- Delete submissions.

---

## Dynamic bindings (data tokens in forms)

Inputs can pre-fill from URL query parameters or from template data using data tokens. This is useful for URL-prefilled forms (e.g., `?email=user@example.com`).

---

## Security

Form submissions go through a two-step challenge flow to prevent naive spam:

1. The runtime fetches a short-lived challenge token on page load.
2. The challenge token is submitted with the form values.

Server-side validation:
- Unknown fields are rejected.
- Required fields are enforced.
- Field types are coerced and validated (email format, URL format, number range, etc.).
- Payload size is capped.

---

## What's next?

- **Display rows from a table on a page** → [Loops](10-loops.md)
- **Add custom fields to a post type** → [Content Writing](04-content-writing.md)
- **Set up roles for who can view submissions** → [Access & Security](13-access-and-security.md)
