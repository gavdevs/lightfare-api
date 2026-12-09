## Why

The Lightfare Light Phone tool needs real nutrition data. FatSecret is the right source (barcode
coverage, serving sizes, macros), but it will not serve a key from a device: OAuth2 tokens must be
minted by a whitelisted server, and their own guidance says mobile apps must not carry client
credentials. A Light Tool Library tool is worse still — Light's builder clones a public commit and
archives the source, so anything in the repo is published.

So the credentials live in one place: a Cloudflare Worker that mints tokens and exposes four shaped,
read-only routes to the app. Everyone using the tool gets real data without an account or a key.

## What Changes

- New Cloudflare Worker (`wrangler` + Hono + TypeScript) deployed on the owner's existing Cloudflare
  account at a `loosewire.dev` hostname.
- OAuth2 `client_credentials` flow against `oauth.fatsecret.com`, with the access token cached in KV
  for 23 h and refreshed once on a 401.
- Four routes: `GET /health`, `GET /search?q=`, `GET /foods/:id`, `GET /barcode/:code`.
- Every response is shaped to the fields a 411 × 472 panel renders — never FatSecret's raw JSON.
- A daily upstream-call budget held in KV; when spent, the Worker returns 503 and stops calling
  FatSecret rather than burning the account's quota.
- No request logging, no analytics, no storage of any query.
- Seeds: `FATSECRET_CLIENT_ID` and `FATSECRET_CLIENT_SECRET` as Worker secrets; the FatSecret account
  whitelists `0.0.0.0/0` and `::/0` because Workers have no static egress IP on a non-enterprise plan.

## Impact

- Affected specs: `fatsecret-proxy` (new capability).
- Affected code: new repository `lightfare-api`; nothing outside it.
- Depends on: the owner's FatSecret Premier Free approval (already granted) and a Cloudflare API token
  for deploy. Neither is needed for `pnpm test` or `pnpm dev`.
- Enables: the Lightfare tool card, which consumes this contract and holds no credentials.
