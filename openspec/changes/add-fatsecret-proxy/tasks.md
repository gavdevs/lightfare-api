# Tasks — add-fatsecret-proxy

## 1. Scaffold

- [ ] 1.1 `package.json` (ESM, exact pins: hono, wrangler, vitest, @cloudflare/vitest-pool-workers, typescript)
- [ ] 1.2 `wrangler.toml`: name `lightfare-api`, `observability.enabled = false`, KV namespace binding `CACHE`,
      vars `FATSECRET_BASE_URL=https://platform.fatsecret.com`, `DAILY_CALL_BUDGET=4000`
- [ ] 1.3 `tsconfig.json`, `vitest.config.ts` with the workers pool, `.gitignore` (`.wrangler/`, `node_modules/`)
- [ ] 1.4 `pnpm test` runs and reports "no tests" rather than failing to start

## 2. Token

- [ ] 2.1 `src/token.ts`: `getToken(env)` — KV read, mint via `POST /connect/token` with Basic auth and
      `grant_type=client_credentials`, store with 23 h TTL
- [ ] 2.2 Single-flight: two concurrent cold requests must mint once, not twice (promise memo per isolate + KV)
- [ ] 2.3 `invalidateToken(env)` used by the 401 path; the retry happens exactly once per request

## 3. Routes

- [ ] 3.1 `GET /health` → `{ok:true, budget:{used,cap}, tokenCached:boolean}`; never leaks a secret
- [ ] 3.2 `GET /search?q=&page=` → up to 20 shaped results, `q` trimmed, 1–80 chars, else 400
- [ ] 3.3 `GET /foods/:id` → one shaped food with serving sizes and per-serving macros
- [ ] 3.4 `GET /barcode/:code` → `food.find_id_for_barcode` then `food.get.v5`; 404 when unknown
- [ ] 3.5 Shaping helper: FatSecret serves either `food` or `foods.food` as object-or-array; normalise both
      (this is the single most common bug in FatSecret clients)

## 4. Guards

- [ ] 4.1 KV daily counter `budget:YYYY-MM-DD`; increment before each upstream call; over cap → 503
      `{"error":"budget_exhausted"}` with no upstream call
- [ ] 4.2 Cache API: `/search` 1 h, `/foods` 24 h, `/barcode` 24 h, keyed without the query string in logs
- [ ] 4.3 Upstream 5xx/timeout → 502 with a generic message; never echo FatSecret's body
- [ ] 4.4 No `console.*` anywhere except a single structured error line with a route name and status

## 5. Tests (all local, no network)

- [ ] 5.1 Stub upstream via `FATSECRET_BASE_URL`: asserts Basic auth header shape and `scope=premier`
- [ ] 5.2 Token cached: two requests, one token mint
- [ ] 5.3 401 then retry: exactly two upstream calls, second with a fresh token
- [ ] 5.4 Budget spent → 503, zero upstream calls
- [ ] 5.5 Shaping: object-vs-array `food`, missing macros default to null (not 0), serving sizes normalised
- [ ] 5.6 Secret hygiene: a response for every route, and every error path, contains neither secret value

## 6. Docs and deploy

- [ ] 6.1 README records the deploy steps, the two secrets, and the IP-whitelist requirement
- [ ] 6.2 `wrangler.toml` route/`workers_dev` decision documented (prefer a `lightfare-api.loosewire.dev`
      custom hostname; no wildcard)
- [ ] 6.3 Live smoke test transcript (owner sets secrets first):
      `curl -s https://lightfare-api.loosewire.dev/health | jq`,
      `curl -s '…/search?q=oatmeal&max=5' | jq '.results[0]'`,
      `curl -s …/barcode/0000000000000 -o /dev/null -w '%{http_code}'`
