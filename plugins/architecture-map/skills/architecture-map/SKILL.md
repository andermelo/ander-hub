---
name: architecture-map
description: Generate an interactive single-page architecture map (HTML + JSON) for any application codebase. Produces a canvas-style node graph organized by architectural categories (pages, providers, services, datasources, external APIs) with a sidebar of selectable flows that highlight the call chain step-by-step. Use when the user asks to "map the architecture", "diagram this app", "create an architecture map", "visualize the codebase", "generate a flow diagram", or wants a single-page visual overview of how their application is structured. Works with any stack — Flutter, React/Next.js, Python, Go, Rails, etc.
---

# Architecture Map

Generate `docs/architecture-map.html` and `docs/architecture-map.json` for a codebase: a visual node-graph dashboard with selectable flows + an underlying structured JSON.

## Output

Two files in the user's `docs/` directory (create it if missing):

- **`docs/architecture-map.html`** — single self-contained file, dark theme, no external assets. Center canvas shows nodes (boxes) organized in columns by category, connected by curved edges. Right sidebar lists named **Flows**; clicking one highlights the call chain on the canvas and shows numbered **Steps** with method signatures.
- **`docs/architecture-map.json`** — structured inventory feeding the same data (metadata, layers, routes, features, services, integrations, dependencies). Useful as a queryable source of truth.

## Workflow

### 1. Inventory the codebase

Before writing anything, build a structured mental model of the app. Delegate the discovery to an **Explore** subagent with `subagent_type: "Explore"` and search breadth "very thorough" — its output protects the main context. Ask the subagent to return, in structured form:

- The **stack** (language, framework, state mgmt, routing, backend)
- All **routes / entry points** (paths, handlers, public vs protected)
- **Features / modules** with their layers (controllers, services, data access)
- **Cross-cutting services** (auth, storage, caching, AI, queues, payments)
- **External integrations** (every third-party API or SaaS the app touches)
- Top-level **dependencies** from the manifest (package.json, pubspec.yaml, requirements.txt, go.mod, Gemfile)

For depth guidance and stack-specific category recommendations, see **[references/inventory-guide.md](references/inventory-guide.md)**.

### 2. Pick categories that fit the stack

The HTML colors nodes by a **category** field. Pick 5–8 categories that match how the codebase is actually organized — don't force Flutter Clean Architecture onto a Rails app.

For category presets per stack, see **[references/categories.md](references/categories.md)**.

### 3. Design 5–8 key flows

Each flow is an ordered chain of nodes representing a real user-visible scenario (sign-in, checkout, upload, generate, etc.). Flows are the centerpiece of the dashboard — pick ones that exercise multiple layers and the most interesting integrations.

For flow design heuristics and what makes a good flow, see **[references/flow-design.md](references/flow-design.md)**.

### 4. Generate the JSON

Read `assets/template.json` as the schema starting point. Fill it with the inventoried data. Write to `docs/architecture-map.json`. Validate it with `python3 -c "import json; json.load(open('docs/architecture-map.json'))"`.

The schema is flexible — keep what fits the stack, drop what doesn't. The HTML only consumes the NODES and FLOWS arrays directly; everything else in the JSON is documentation/source-of-truth.

### 5. Generate the HTML

Read `assets/template.html`. It is a complete, self-contained file with two sentinel-marked sections:

```js
// NODES:START
const NODES = [/* nodes go here */];
// NODES:END

// FLOWS:START
const FLOWS = [/* flows go here */];
// FLOWS:END
```

Plus header sentinels for title + description:

```html
<!-- title:start -->Styli — <span class="accent">Architecture &amp; Flows</span><!-- title:end -->
<!-- desc:start -->Default description<!-- desc:end -->
```

Use the **Edit** tool to replace each sentinel section with generated content. Do NOT rewrite the whole file — keep the styles + JS engine intact. Write the result to `docs/architecture-map.html`.

#### Node shape

```js
{ id:'unique_id', cat:'page', label:'visible_label', sub:'subtitle', col:1, row:1 }
```

- `id` — unique identifier (snake_case), referenced by edges
- `cat` — one of: `page`, `provider`, `usecase`, `repo`, `datasource`, `service`, `external`, `domain` (or custom — see categories.md)
- `label` — displayed name, monospace
- `sub` — small subtitle under label (max ~30 chars)
- `col` — column number (1-indexed). Higher = further right. Categories should cluster in columns.
- `row` — row position (decimals OK, e.g. `2.5` to sit between rows 2 and 3)

#### Flow shape

```js
{
  id: 'flow_login',
  title: 'Google sign-in',
  desc: 'OAuth → backend session',
  edges: [
    ['login_page','auth_provider'],
    ['auth_provider','auth_service'],
    ['auth_service','ext_supabase'],
  ],
  steps: [
    { from:'login_page', to:'auth_provider', sig:'signIn()', desc:'User taps the button' },
    ...
  ]
}
```

- `edges` — ordered array of `[fromNodeId, toNodeId]` pairs. The order determines step numbers.
- `steps` — one entry per edge, in the same order. `sig` is a method/API signature (monospace); `desc` is one sentence of plain language.

### 6. Open the result

After writing both files, open the HTML in the user's default browser so they can see it immediately:

```bash
# macOS
open -a "Google Chrome" docs/architecture-map.html
# Linux
xdg-open docs/architecture-map.html
# Windows
start docs/architecture-map.html
```

## Layout tips

- **8 columns max.** The canvas is 1180px wide. More than 8 cols compresses everything.
- **Cluster by category in columns.** Pages on the far left, external services on the far right is the most readable pattern. Don't intermix.
- **Use decimal rows** (`row: 2.5`) when two nodes need to fit between integer rows — common for the Services column which typically has many nodes.
- **Keep node labels short.** Monospace ~13 chars max before it gets cramped.
- **Skip redundant nodes.** If five features all hit the same Postgres database, draw one `ext_postgres` external node — not five. Edges fan in.

## Sanity checks before finishing

- Every `edge` pair references node `id`s that exist in `NODES`. A typo silently breaks the highlight.
- Every flow has `steps.length === edges.length`. Step numbers are derived from edge order.
- The first flow in the array is selected on page load — put the most representative flow first.
- HTML validates as a single file with no external resources (the template inlines everything).
- JSON parses with `python3 -m json.tool docs/architecture-map.json > /dev/null`.

## When to use only the JSON

If the user asks for *just* an inventory or queryable source of truth, skip the HTML and produce only `architecture-map.json`. The JSON schema is independent and useful on its own (feeding into other tools, CI checks, AI context, etc.).
