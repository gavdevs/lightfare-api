## ADDED Requirements

### Requirement: Credential isolation

The Worker SHALL hold the FatSecret client credentials as Cloudflare secrets and SHALL NOT expose
them in any response body, header, error message, log line, or committed file.

#### Scenario: Secrets never reach a client

- **WHEN** any route is requested, including error paths and upstream failures
- **THEN** the response contains neither the client id nor the client secret, and no response header echoes them

#### Scenario: Repository carries no credential

- **WHEN** the repository is built with the official builder or cloned by a stranger
- **THEN** no secret value exists in the tree, in `wrangler.toml`, or in test fixtures

### Requirement: OAuth2 token lifecycle

The Worker SHALL obtain tokens with the OAuth2 `client_credentials` grant from
`oauth.fatsecret.com`, cache the token in KV, reuse it across requests, and refresh it at most once
per request after a 401.

#### Scenario: Token is reused

- **WHEN** two searches arrive within the token's lifetime
- **THEN** exactly one token is minted and both upstream calls carry the same bearer token

#### Scenario: Expired token is refreshed once

- **WHEN** the upstream returns 401 for a call made with a cached token
- **THEN** the Worker invalidates the token, mints one new token, retries the call once, and returns the retry's result

### Requirement: Shaped, minimal payloads

The Worker SHALL return only the fields the Light Phone tool renders — identifier, name, brand,
per-serving kilocalories, protein, carbohydrate, fat, and serving descriptions — and SHALL normalise
FatSecret's object-or-array encoding of `food` and `foods.food` into a consistent shape.

#### Scenario: Single food or list of foods

- **WHEN** FatSecret returns `food` as an object for one result and as an array for many
- **THEN** both are returned as a uniform array of shaped results

#### Scenario: Missing nutrition

- **WHEN** a food omits a macro value
- **THEN** the field is null rather than zero, so the app can render "unknown" instead of "none"

### Requirement: Daily upstream budget

The Worker SHALL track upstream calls per UTC day in KV and SHALL stop calling FatSecret once a
configured budget is spent, answering 503 with a stable, machine-readable error.

#### Scenario: Budget exhausted

- **WHEN** the day's call count has reached `DAILY_CALL_BUDGET`
- **THEN** the Worker returns 503 with `{"error":"budget_exhausted"}` and makes no upstream request

### Requirement: Response caching

The Worker SHALL cache successful responses in the Cache API — one hour for searches, twenty-four
hours for foods and barcodes — to keep the account's call budget for genuinely new queries.

#### Scenario: Repeated lookup

- **WHEN** the same barcode is requested twice within a day
- **THEN** the second request is served from cache with no upstream call and no budget increment

### Requirement: No request logging

The Worker SHALL NOT log request URLs, query strings, barcodes, or response bodies; observability
SHALL be disabled in configuration.

#### Scenario: Search text is not retained

- **WHEN** a user searches for a food by name
- **THEN** no log, metric label, or stored object contains that text

### Requirement: Narrow surface

The Worker SHALL expose only `GET /health`, `GET /search`, `GET /foods/:id` and `GET /barcode/:code`,
and SHALL NOT accept a caller-supplied upstream path, host, or URL.

#### Scenario: Arbitrary proxying is impossible

- **WHEN** a caller attempts to pass an endpoint or host parameter
- **THEN** the parameter is ignored or rejected with 400; the upstream host is fixed in configuration

### Requirement: Graceful upstream failure

The Worker SHALL map FatSecret failures to its own stable errors and SHALL NOT forward upstream
response bodies or stack traces.

#### Scenario: Upstream outage

- **WHEN** FatSecret returns a 5xx or the request times out
- **THEN** the Worker returns 502 with a generic message and the app can show a one-line retry hint
