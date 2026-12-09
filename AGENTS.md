# AGENTS.md — lightfare-api

A Cloudflare Worker that fronts the FatSecret Platform API for the Lightfare Light Phone tool.
It exists for one reason: FatSecret will not let an individual device hold the client credentials,
and a public tool's source is archived by Light's builder, so the key can never ship in the app.

## Hard constraints

- **The secret never leaves the Worker.** `FATSECRET_CLIENT_ID` / `FATSECRET_CLIENT_SECRET` are
  Cloudflare secrets (`wrangler secret put`), never in `wrangler.toml`, never in git, never in a test
  fixture, never in a response or error message. A test asserts no secret value can reach a response body.
- **No request logging.** `observability.enabled = false`. Search text is personal data: it says what
  someone ate or is about to eat. Do not add `console.log(req.url)` "for debugging" — that is the whole
  privacy claim gone.
- **Only what the tool needs.** Response shaping is a feature: the phone gets `id, name, brand, per-serving
  kcal/protein/carb/fat, serving sizes`. Never proxy FatSecret's raw JSON.
- **Narrow surface.** Only the four routes in the spec. No generic pass-through, no arbitrary endpoint
  parameter, no user-supplied URL.
- **Budget guard.** FatSecret Premier Free is call-capped. Track the day's call count in KV and stop
  calling upstream once the configured budget is spent, returning 503 with a plain message.
- **Attribution.** FatSecret requires "Powered by fatsecret". It belongs in the app, but this repo's
  README states it too so nobody ships without it.

## Stack

Wrangler + Hono + TypeScript, ESM only, `vitest` with `@cloudflare/vitest-pool-workers`.
Exact dependency versions, no `^`/`~` ranges. Node 22 to run tooling (`PATH=/usr/sbin:/usr/bin:$PATH`).

## Commands

```bash
pnpm install
pnpm test          # vitest, runs in workerd
pnpm dev           # wrangler dev --local, FATSECRET_BASE_URL may point at a stub
pnpm deploy        # wrangler deploy (owner-only: needs the real secrets)
```

`FATSECRET_BASE_URL` exists so tests and `dev` can run against a local stub. It must default to
`https://platform.fatsecret.com` and must not be settable by a request.

## FatSecret facts this repo depends on

- OAuth2 `client_credentials`: `POST https://oauth.fatsecret.com/connect/token`,
  `Authorization: Basic base64(id:secret)`, `grant_type=client_credentials`, optional `scope=premier`.
  Tokens are valid 24 h — cache in KV with a short safety margin, and refresh on a 401 once, not in a loop.
- The API blocks a key whose source IP is not whitelisted. Workers have **no static egress IP** on any
  non-enterprise plan, so the account whitelists `0.0.0.0/0` and `::/0` (FatSecret support's own
  recommendation for cloud/mobile). This means the Worker secret is the only control — hence the rules above.
- Search: `foods.search.v5` (`search_expression`, `max_results`, `page_number`, `generic`, `regional`,
  `language`). Food detail: `food.get.v5` (`food_id`). Barcode: `food.find_id_for_barcode`
  (`barcode`) then `food.get.v5` — Premier only.
- Premier Free is for startups under $1M revenue: the app must stay free of ads and paywalls.

## Verification

- `pnpm test` green with no network: a stub upstream proves token caching, 401 refresh-once, budget stop,
  response shaping and error mapping.
- `vitest` case asserting the exact request headers sent upstream (Basic auth, bearer, no secret echo).
- A `curl` transcript in the change's tasks for the live smoke test, run only after the owner sets secrets.
