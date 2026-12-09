# lightfare-api

A small Cloudflare Worker in front of the FatSecret Platform API, for the Lightfare calorie
tracker on the Light Phone III.

FatSecret refuses to serve a key whose source IP is not whitelisted, and a Light Tool Library
tool has its source published at build time — so the app cannot hold the credentials. This Worker
holds them, mints OAuth2 tokens, and hands the phone only the fields it needs.

```
phone  ──GET /search?q=oats──▶  worker  ──Bearer──▶  platform.fatsecret.com
                                   │
                                   └── KV: token, daily call budget
```

- No accounts, no per-user data stored, no request logging.
- Response shaped for a 411 × 472 screen: name, brand, kcal, P/C/F, serving sizes.
- Powered by [fatsecret](https://platform.fatsecret.com).

Open source so anyone can audit what leaves the phone. Deploy notes and the change spec live in
`openspec/changes/add-fatsecret-proxy/`.
