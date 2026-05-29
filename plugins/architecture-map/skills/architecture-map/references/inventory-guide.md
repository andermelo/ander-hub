# Inventory guide

How to discover the architecture of an unknown codebase efficiently. The output of this phase feeds NODES + FLOWS in the HTML and the structured `architecture-map.json`.

## Delegate to an Explore subagent

For anything beyond a tiny repo, don't inventory yourself — spawn an **Explore** subagent. It reads excerpts only, so you keep the main context clean and can run multiple lookups concurrently.

Example prompt:

> Search breadth: very thorough.
> Repo root: `<abs path>`.
> Return a structured report with:
> 1. Stack (language, framework, state mgmt, routing, backend)
> 2. Every route/path and its handler/page
> 3. Each feature module — controllers, services, data access classes
> 4. Cross-cutting services (auth, queue, cache, storage, AI)
> 5. External integrations (every third-party SDK or HTTP endpoint)
> 6. Top-level dependencies from the package manifest
> Each item should be one line. Target 600–1000 lines.

If the subagent output exceeds 25KB and you can't read it, split with:
```bash
python3 -c "import json; d=json.load(open('PATH')); open('/tmp/p.txt','w').write(d[0]['text'])"
```
then read `/tmp/p.txt` in chunks.

## What to extract per stack

| Stack | Routes | Features | Services | Integrations |
|---|---|---|---|---|
| **Flutter** | `app_router.dart`, `GoRouter` config | `lib/features/<name>/` | `lib/core/services/` | grep for SDK imports |
| **Next.js** | `app/**/page.tsx`, `pages/**` | `app/(feature)/` folders | `lib/services/`, `lib/api/` | grep `process.env.` + SDK imports |
| **Express/Node** | route files registered in app | controller dirs | service dirs | env keys + `require/import` |
| **Rails** | `config/routes.rb` | `app/controllers/`, `app/models/` | `app/services/` | gem list + ENV |
| **Python/FastAPI** | `@app.get/post` decorators | router files | service modules | `requirements.txt` + ENV |
| **Go** | `mux.HandleFunc` / chi router | package dirs | service files | `go.mod` + env |

## Manifest files to read

Always check:
- `package.json` / `pubspec.yaml` / `requirements.txt` / `go.mod` / `Gemfile` / `Cargo.toml`
- `.env.example` (lists integrations even without secrets)
- `CLAUDE.md` or `README.md` if present (often has stack + integration notes)
- CI/CD config (`.github/workflows/`) for hidden deploy targets

## Spotting external integrations

Search for these patterns:
- SDK imports: `import { Supabase`, `from openai import`, `from anthropic import`, `purchases_flutter`, `RevenueCat`, `firebase`, `sentry`, `posthog`, `mixpanel`, `stripe`, `aws-sdk`
- Env var prefixes: `SUPABASE_`, `OPENAI_`, `STRIPE_`, `FIREBASE_`, `PINECONE_`, `AWS_`, `SENTRY_`, `REVENUECAT_`
- Domain references in code: `*.googleapis.com`, `*.openai.com`, `*.supabase.co`, `*.cloudflare.com`, `*.pinecone.io`

## Heuristics for sizing

- A codebase with **<5 features** can use a single flat layer (no domain/data split needed).
- **5–15 features** benefits from grouping by domain in the JSON, but the HTML still fits.
- **>15 features** — pick the **most important 10–12** for the HTML. Document the rest in JSON only. The canvas does not scale beyond ~50 nodes.

## What NOT to include

- Build tools (webpack, esbuild, vite) — these are noise unless the question is about the build itself.
- Test frameworks unless tests **are** part of the architecture (e.g. test-driven SDKs).
- Generated code directories (`*.g.dart`, `__pycache__`, `node_modules`, `dist`).
- Internal utility modules with no external surface (string helpers, math utils).
