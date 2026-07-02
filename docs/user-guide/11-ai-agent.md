# AI Agent

Build pages, write CSS, and edit content by describing what you want in plain text. The AI agent runs inside the visual editor and executes real edits on the canvas.

---

## Overview

The AI agent is a model-powered assistant embedded in the Site workspace. It can:

- **Build page structure** — insert semantic HTML sections, converted to first-class, editable nodes.
- **Write CSS** — author and edit CSS classes on the canvas, then attach them to nodes.
- **Edit existing nodes** — update props, restructure sections, replace content.
- **Read site context** — understand which modules are available, what pages exist, and the current page state.

```mermaid
sequenceDiagram
    participant You
    participant AgentPanel
    participant InstaticServer
    participant AI_Model
    participant Canvas

    You->>AgentPanel: "Add a hero section with a headline and CTA"
    AgentPanel->>InstaticServer: POST /admin/api/ai/chat/site
    InstaticServer->>AI_Model: Message + page snapshot + tools
    AI_Model-->>InstaticServer: Tool call: insertHtml(...)
    InstaticServer-->>AgentPanel: toolRequest event
    AgentPanel->>Canvas: Execute insertHtml on editor store
    Canvas-->>AgentPanel: Tool result
    AgentPanel->>InstaticServer: POST /admin/api/ai/tool-result
    InstaticServer->>AI_Model: Tool result
    AI_Model-->>InstaticServer: Done
    InstaticServer-->>AgentPanel: Stream end
    AgentPanel->>You: "Done! I've added a hero section."
```

---

## Setting up the AI agent

Before using the agent, you need to connect an AI provider.

### Step 1: Add a provider credential

1. Go to **Settings → AI**.
2. Click **Add credential**.
3. Choose a provider:

| Provider | Model options | Notes |
|---|---|---|
| **Anthropic** | Claude 3.5 Sonnet, Claude 3 Haiku, etc. | Recommended for quality |
| **OpenAI** | GPT-4o, GPT-4o mini, etc. | Good for speed/cost balance |
| **OpenRouter** | Any model via openrouter.ai | Single key for many models |
| **Ollama** | Any local model | Runs entirely on your machine |
| **Custom** | Any OpenAI-compatible endpoint | Self-hosted models |

4. Enter your API key (for cloud providers) or endpoint URL (for local providers).
5. Save. The credential is encrypted with your `INSTATIC_SECRET_KEY`.

> **Required:** `INSTATIC_SECRET_KEY` must be set in your environment to save credentials. See [Getting Started](01-getting-started.md#environment-variables).

### Step 2: Set a default model

In **Settings → AI → Defaults**, set the default model for site editing. This is the model used when you open the agent panel.

---

## Using the agent panel

1. Open a page in the Site workspace.
2. Click the **Agent** button in the left sidebar (or press the shortcut shown in the editor).
3. The Agent panel opens as a chat interface.
4. Type your request and press Enter.

### Example prompts

| Prompt | What happens |
|---|---|
| "Add a hero section with a big headline and a blue CTA button" | Inserts a semantic hero layout as real editable nodes |
| "Make the font size on the heading larger and bold" | Updates the heading's CSS class or inline style |
| "Create a three-column feature grid with icons and descriptions" | Builds the full layout |
| "Replace the lorem ipsum placeholder text with copy about a travel agency" | Updates text nodes with new content |
| "Add hover effects to all buttons" | Writes CSS for the button class |
| "Move the navigation above the hero" | Reorders nodes in the page tree |

### How the agent builds structure

The agent writes semantic HTML (e.g., `<section>`, `<article>`, `<h2>`, `<p>`) and submits it through the same HTML import pipeline that processes pasted HTML. The result is a set of real, editable `PageNode`s — not an embedded block of raw HTML.

### How the agent writes CSS

CSS is submitted the same way a human would paste it: as a `<style>` block with class definitions, or as `class=` attributes on specific elements. Every selector becomes a CSS class in your site's class registry. You can edit the generated classes in the Classes panel afterward.

---

## Agent tools (what it can do)

The agent has access to 35 tools:

### Read tools (run server-side)
- List available modules
- Read the current page snapshot
- List pages on the site
- Read CSS classes
- List loop sources

### Write tools (execute in the browser)
- `insertHtml` — insert a new HTML subtree at a position
- `replaceNodeHtml` — replace an existing node's subtree
- `applyCss` — author or update a CSS rule
- `assignClass` / `removeClass` — attach/detach classes on nodes
- `updateNodeProp` — change a single node property
- `moveNode` — reorder/reparent a node
- `deleteNode` — remove a node
- `duplicateNode` — copy a node
- `wrapNode` — wrap a node in a container
- `renameNode` — rename a node in the Layers panel
- `setBreakpointOverride` / `clearBreakpointOverride` — manage responsive overrides
- `openPage` — navigate to a different page for editing
- … and more

---

## Reviewing agent changes

Every agent action goes through the same mutation pipeline as a manual edit — which means:

- **Undo works.** Press ⌘Z to undo any edit the agent made.
- **The layer tree updates live** as the agent works.
- **You can edit agent-created nodes** like anything else you built.

The agent does not have a separate "agent history" — its edits are in your normal undo stack.

---

## Conversation history

The agent remembers the conversation within a session. You can:

- Ask follow-up questions without re-explaining context.
- Say "make it bigger" and it understands you mean the last element it touched.
- Ask it to undo: "undo that change" — it will call the `deleteNode` or revert tool.

Conversations are persisted so you can close the panel and pick up where you left off.

---

## Switching models mid-conversation

In the agent panel header, you can switch the model at any time. The new model takes over for subsequent messages in the same conversation.

---

## AI usage and cost tracking

In **Settings → AI → Audit**, admins can see:

- Token usage per user
- Token usage per model
- Token usage per day
- Estimated cost (for providers that report pricing)

This gives you visibility into who's using the agent and what it costs.

---

## Privacy and data

- Your page content is sent to the AI provider you configure.
- API keys are encrypted at rest with `INSTATIC_SECRET_KEY`.
- No data is sent to Instatic's servers — the request goes directly from your Instatic instance to your chosen provider.
- Instatic does not use provider SDKs — it talks to the provider's REST API directly.

---

## What's next?

- **Build a full page with the AI** → [Visual Editor](03-visual-editor.md)
- **Let the AI write content** → [Content Writing](04-content-writing.md)
- **Set access controls for AI features** → [Access & Security](13-access-and-security.md)
