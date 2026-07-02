# Visual Components

Build a piece of UI once and reuse it across your whole site. Change the component and every instance updates.

---

## What is a Visual Component?

A Visual Component (VC) is a reusable subtree with typed **parameters** and named **slots**.

- **Parameters** are configurable values passed in at each usage — like a card's title, image, or background color.
- **Slots** are named regions where callers can inject custom content nodes.

Visual Components live in the **Components** section of the left panel in the Site workspace. They're edited like pages but used like reusable building blocks.

```mermaid
graph TD
    A[Define Visual Component\nCard with title + image params] --> B[Place on Home page]
    A --> C[Place on Blog page]
    A --> D[Place on About page]
    B & C & D --> E[Edit VC once\n→ all instances update]
```

---

## Creating a Visual Component

1. In the Site workspace left panel, switch to the **Components** tab.
2. Click **New component**.
3. Give it a name (e.g., `Card`, `Hero`, `Pricing Row`).
4. Build the component's tree on the canvas — add modules, set styles, and add parameters.

---

## Parameters

Parameters are the "API" of your component — the values that change per instance.

### Parameter types

| Type | Stores | Example |
|---|---|---|
| `string` | Text | Card title, button label |
| `number` | Number | Column count, delay milliseconds |
| `boolean` | true/false | Show border, enable animation |
| `color` | Color value | Background color, text color |
| `url` | URL string | Link destination |
| `image` | Media file | Card thumbnail, avatar |
| `enum` | One of a fixed list | Variant (primary/secondary/ghost), size (sm/md/lg) |
| `richText` | Formatted text | Description with bold and links |
| `slot` | Content region | Header slot, footer slot |

### Adding a parameter

1. Open the **Params** tab in the right panel (when editing a VC, not a page).
2. Click **Add parameter**.
3. Set the name, type, default value, and description.
4. For `enum` type, add the allowed values.

### Binding a parameter to a node property

1. Select a node inside the VC editor (e.g., a Heading).
2. In the properties panel, click the **binding icon** next to the property you want to bind.
3. Choose the parameter from the list.

Now when someone uses the VC and sets a value for that parameter, the node property updates automatically.

---

## Slots

A slot is a named region inside a VC where callers can put their own content. This is useful for card footers, sidebar widgets, or any place where the content varies while the structure is consistent.

### Adding a slot outlet to a VC

1. In the VC editor, add a **Slot Outlet** module where the injected content should appear.
2. Set the **Slot name** property (e.g., `body`, `footer`, `actions`).

### Filling a slot when using a VC

When you place the VC on a page, a **slot instance** node appears as a child for each declared slot. Add your custom content inside that slot instance.

```mermaid
graph TD
    A[VC: Card\nSlot: body\nSlot: footer] --> B[Usage on page]
    B --> C[base.visual-component-ref]
    C --> D[slot-instance: body\n← your content here]
    C --> E[slot-instance: footer\n← your content here]
```

---

## Using a Visual Component on a page

1. Open the module picker on the canvas.
2. Switch to the **Components** tab.
3. Find your VC and drag or click it onto the canvas.
4. Select it on the canvas to see the parameter inputs in the properties panel.
5. Fill in the parameter values for this instance.

---

## Editing a Visual Component

1. In the Components tab, click a component to open it in the editor.
2. Make your changes (add/remove nodes, change styles, adjust parameters).
3. Save.

All instances of this VC on every page reflect the changes immediately after you publish.

---

## Recursion guard

Visual Components cannot reference themselves (directly or through a chain of other VCs). The editor blocks any insertion that would create a cycle:

```
✗ Card → CardList → Card (cycle blocked)
✓ Card → Icon (no cycle)
```

This guard runs before the mutation is applied, so you'll see a warning toast if a drop would create a cycle.

---

## Component variants

A single VC can have multiple visual variants via an `enum` parameter. For example, a Button VC with a `variant` param (`primary`, `secondary`, `ghost`) can use a conditional class approach:

1. Add an `enum` param named `variant` with options `primary`, `secondary`, `ghost`.
2. In the VC, bind the button's class to `variant`.
3. In your CSS class registry, write `.btn-primary`, `.btn-secondary`, `.btn-ghost` rules.

---

## Visual Components vs. Templates

| | Visual Component | Template |
|---|---|---|
| Reused across pages | ✓ | ✓ |
| Wraps page content | ✗ | ✓ |
| Has parameters | ✓ | ✗ |
| Has slots | ✓ | Uses Content Outlet |
| Edited in | Site workspace → Components | Site workspace → Pages |

Use a **template** for global layout (header/footer). Use a **Visual Component** for a reusable block within a page.

---

## What's next?

- **Use a Visual Component with a loop** → [Loops](10-loops.md)
- **Build a component with an AI** → [AI Agent](11-ai-agent.md)
- **Write a plugin that adds components** → [Plugins](12-plugins.md)
