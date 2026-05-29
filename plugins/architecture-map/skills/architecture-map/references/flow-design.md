# Flow design

Flows are the centerpiece of the architecture map. Pick the right ones and the dashboard tells the whole story.

## What makes a good flow

A good flow:
1. **Crosses multiple layers** — touches at least 3 columns (page → service → external).
2. **Uses real method names** — `SignInWithGoogle.call()`, not `doStuff()`. Pull from the codebase.
3. **Has a recognizable name** — "Google sign-in", "Place order", "Upload photo". One short noun phrase.
4. **Is end-to-end** — covers a complete user-visible scenario, not a fragment.
5. **Exercises an external integration** — flows that stop at the database are less interesting than flows that hit a third-party API.

## How many flows

- **Minimum 5** — fewer and the right panel looks empty.
- **Sweet spot: 6–8** — covers the app's golden paths without becoming a wall of text.
- **Max ~10** — beyond this, users skim instead of read.

## Picking flows

Run through these prompts and pick the ones that exist:

1. **Sign-up / sign-in** — almost every app has one. Often the simplest demo flow.
2. **Primary create action** — what does the user actually create? Upload a photo, post a message, place an order, generate a report.
3. **Primary read action** — feed/dashboard/list view that pulls from multiple sources.
4. **Primary update action** — editing the most important entity.
5. **Payment / subscription** — if the app has paid features.
6. **Notifications / real-time** — push, websockets, realtime DB.
7. **External AI call** — if the app uses LLMs/AI, show the full chain.
8. **Background work** — queues, cron, batch processing.
9. **Logout / account deletion** — useful for showing cleanup paths.

Prefer flows that **use different external services**. If three flows all hit Supabase only, two of them are redundant on the diagram.

## Edge ordering

`edges` is an **ordered** list — the order determines step numbers and visual sequence. Always sequence so the user can read top-to-bottom-of-steps and watch the diagram light up left-to-right.

A flow's first edge should start at the user-facing node (page/route). The last edge should end at the deepest dependency (external service or database).

## Steps array

Every step:
- **`from` / `to`** — must match an `edges` pair in the same position.
- **`sig`** — one-line method signature in monospace. Examples:
  - `signInWithGoogle()`
  - `GenerateLook.call(occasion: "casual")`
  - `POST /api/orders`
  - `Stripe.checkout.sessions.create(...)`
- **`desc`** — one sentence in plain language explaining what happens here. Be specific (mention the data being passed, side effects, validations).

## Anti-patterns

- **Flow with 2 edges** — looks lazy. Either fold it into another flow or expand it with the missing intermediate nodes.
- **Flow with 15+ edges** — too detailed for the canvas. Split into two flows ("upload" + "process").
- **Repeated text in steps** — if every step says "Datasource calls Supabase," you're not adding value. Each step should describe what's distinct about that hop.
- **Cycle edges** — A → B → A. The renderer handles it visually but it confuses step numbering. Prefer A → B then add a separate flow for B → A if needed.
- **Orphan flows** — flows whose nodes don't appear in any other flow look isolated on the canvas. Either link them or drop them.

## Example: minimum viable flow

```js
{
  id: 'flow_login',
  title: 'Google sign-in',
  desc: 'OAuth via the auth provider',
  edges: [
    ['login_page','auth_provider'],
    ['auth_provider','auth_service'],
    ['auth_service','ext_supabase'],
  ],
  steps: [
    { from:'login_page', to:'auth_provider', sig:'signInWithGoogle()', desc:'User taps the Continue with Google button.' },
    { from:'auth_provider', to:'auth_service', sig:'AuthService.signIn(...)', desc:'Notifier delegates to the auth service which manages tokens.' },
    { from:'auth_service', to:'ext_supabase', sig:'GoTrueClient.signInWithIdToken(...)', desc:'Tokens stored in secure storage; session stream emits the new user.' },
  ]
}
```

3 edges, 3 steps, hits an external service, uses real method names. This is the minimum bar.
