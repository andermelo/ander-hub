# Node categories per stack

The HTML colors nodes by their `cat` field. Available categories and their CSS colors:

| `cat` value     | Color   | Typical usage                              |
|-----------------|---------|--------------------------------------------|
| `page`          | purple  | UI surfaces — pages, screens, components   |
| `provider`      | cyan    | State management — providers, stores, hooks|
| `usecase`       | amber   | Business logic — use cases, commands       |
| `repo`          | green   | Repository interfaces or impls             |
| `datasource`    | yellow  | Concrete datasources — API/DB clients      |
| `service`       | pink    | Cross-cutting services                     |
| `external`      | red     | Third-party APIs / SaaS                    |
| `domain`        | gray    | Domain entities (rarely shown directly)    |
| `extra1`        | blue    | Stack-specific extras (e.g. middleware)    |
| `extra2`        | gold    | Stack-specific extras (e.g. workers)       |

## Presets per stack

### Flutter / Clean Architecture
```
page → provider → usecase → repo → datasource → service → external
  1       2          3        4         5           6         7
```
- Col 1: pages
- Col 2: Riverpod / Bloc providers
- Col 3: use cases (domain)
- Col 4: repository interfaces (or impls if simpler)
- Col 5: datasources (Supabase/HTTP)
- Col 6: cross-cutting services (auth, AI, cache)
- Col 7: external SaaS

### Next.js / App Router
```
page → server-action → service → datasource → external
  1         2             3          4           5
```
- Col 1: pages / route handlers (`page` cat)
- Col 2: server actions / API routes (`usecase` cat)
- Col 3: services (`service` cat)
- Col 4: ORM clients / external SDKs wrappers (`datasource` cat)
- Col 5: external services (`external` cat)

### Express / Node API
```
route → controller → service → model → db → external
  1         2          3        4      5       6
```
Use `page` for routes (entry points), `usecase` for controllers, `service` for services, `repo` for models, `datasource` for DB clients, `external` for SaaS.

### Rails MVC
```
route → controller → service → model → db → external
```
Same column mapping as Express. Rails-specific: jobs/workers go in `extra1`.

### Python / FastAPI
```
endpoint → router → service → repository → db → external
   1         2        3           4         5       6
```

### Go services
```
handler → service → repository → db → external
   1         2          3          4       5
```

## Picking columns

- **Left-most column = user-facing entry** (page, route, API endpoint).
- **Right-most column = external systems** (databases, SaaS APIs, third-party services).
- **Layers grow inward** from left to right, roughly: surface → orchestration → data access → external.

## Custom categories

If the stack needs more categories than the 8 built-in colors:
1. Pick `extra1` or `extra2` for stack-specific concepts (e.g. *middleware*, *workers*, *jobs*, *webhooks*).
2. Update the legend in `<!-- legend:start -->` to label the new color.
3. Don't add more than 10 colors total — the canvas gets noisy past that.

## Anti-patterns

- **Don't put services in the same column as datasources.** Services orchestrate; datasources execute. Mixing them defeats the layout.
- **Don't put external nodes anywhere but the right.** The "data flows to the right" convention is what makes flows readable.
- **Don't create one `external` node per call.** If your app hits Supabase from 12 places, draw one `ext_supabase` node and let 12 edges fan in.
