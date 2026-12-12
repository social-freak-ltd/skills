---
name: socialfetch
description: >-
  Onboard coding agents to Social Fetch, a public social data / social media
  scraper API (REST) for Reddit, TikTok, Instagram, X/Twitter, YouTube, and
  more. Read llms.txt / agents.txt / llms-endpoints.txt / llms-{platform}.txt,
  connect hosted MCP (OAuth or x-api-key), call POST /v1/ask, create an API key for REST/SDK,
  and never invent endpoints. Use when the user mentions Social Fetch,
  socialfetch.dev, social data API, MCP social tools, Reddit/TikTok/Instagram
  scrapers via API, or agent workflows that fetch public profiles, posts,
  transcripts, or metrics.
---

# Social Fetch

Social Fetch is a versioned public REST API (`https://api.socialfetch.dev`) for normalized **public** social data: profiles, posts, comments, transcripts, engagement, search. Think of it as a hosted social media scraper API: you call documented HTTP routes; Social Fetch maintains the live fetch path. One `sfk_â€¦` API key (REST, SDK, or MCP). Hosted MCP prefers OAuth. Responses use a `{ data, meta }` envelope.

**Platforms (non-exhaustive):** Reddit, TikTok, Instagram, X/Twitter, YouTube, Facebook, LinkedIn, Threads, Telegram, GitHub, Spotify, Rumble, Snapchat, plus general web extraction. Platform hubs: https://www.socialfetch.dev/platforms. Reddit: https://www.socialfetch.dev/platforms/reddit.

**Docs / pricing:** https://www.socialfetch.dev/docs Â· https://www.socialfetch.dev/pricing Â· credits metering: https://www.socialfetch.dev/docs/credits.mdx

This skill teaches agents how to integrate Social Fetch correctly. Prefer live docs and catalogs over training data. **Never invent paths, operation IDs, or field names.**

## Hard rules

1. **Do not invent endpoints.** Only use operations listed in `/llms-endpoints.txt`, `/llms-{platform}.txt`, `/llms.json`, OpenAPI, or MCP tool schemas. If a route is not listed, it does not exist for you.
2. **Orient before coding.** Read `https://www.socialfetch.dev/llms.txt` and `https://www.socialfetch.dev/agents.txt` first, then look up the specific route.
3. **HTTP 200 is not "found".** Many lookups return `data.lookupStatus` (`found`, `not_found`, `private`, â€¦) with HTTP 200. Treat that as data, not a transport failure. Do not retry `not_found` hoping for a different answer, because it is billed.
4. **Log `meta.requestId` on success and `error.requestId` on failure.** Quote it in support requests (`support@socialfetch.dev`).
5. **Keep API keys server-side.** Never put `sfk_â€¦` in browser bundles, mobile apps, or public repos. Prefer MCP OAuth. If the client cannot complete OAuth, set `headers["x-api-key"]` from an env var, and do not commit the key or put it in the URL.

## Recommended reading order

Fetch these (curl, browser tool, or MCP `docs_read`) in order:

1. `https://www.socialfetch.dev/llms.txt`: orientation, workflow, economics
2. `https://www.socialfetch.dev/agents.txt`: auth rules, pagination, crawl allowlist
3. `https://www.socialfetch.dev/llms-endpoints.txt`: every operation with a link to that route's markdown page (prefer this over parsing OpenAPI for discovery), or `https://www.socialfetch.dev/llms-{platform}.txt` when you already know the platform (example: `/llms-tiktok.txt`)
4. The linked `.mdx` page for the route you are implementing (append `.mdx` to docs URLs, or use MCP `docs_read`)
5. `https://www.socialfetch.dev/docs/quickstart.mdx`: auth and first request
6. `https://www.socialfetch.dev/openapi.json`: only for codegen / exact schemas

Also useful:

- `https://www.socialfetch.dev/llms.json`: structured operation inventory for tool registration
- `https://www.socialfetch.dev/docs/errors.mdx`: envelopes, `lookupStatus`, retries
- `https://www.socialfetch.dev/docs/credits.mdx`: what bills and what does not
- `https://www.socialfetch.dev/pricing`: credit packs and plans
- `https://www.socialfetch.dev/docs/integrations/mcp.mdx`: MCP install and OAuth
- `https://www.socialfetch.dev/docs/integrations/skills.mdx`: this skill's install docs
- `https://www.socialfetch.dev/platforms`: per-platform hubs (Reddit, TikTok, Instagram, â€¦)

Docs pages are available as markdown (same path with `.mdx`, or `Accept: text/markdown` where supported). So are `/pricing`, `/platforms/{platform}` (and its endpoint pages), `/glossary/{slug}`, `/use-cases/{slug}`, `/data/{slug}` and `/answers/{slug}` (question-titled answers; index at `/answers`); `/pricing.mdx` has the current free tier and per-credit rates.

## Choose a path: MCP vs REST

| Goal | Use |
| --- | --- |
| Prototype in Cursor / Claude / VS Code | Hosted MCP + OAuth (or `x-api-key` if the client never prompts) |
| Production server code, CI, backends | REST or `@socialfetch/sdk` + `x-api-key` |
| Explore which route fits a question | `POST /v1/ask` or MCP `nl_ask_post` |
| Ship a stable workflow | Pin the typed route / MCP tool from `data.routedOperation` |

Details: [MCP connection guide](https://www.socialfetch.dev/docs/integrations/mcp.mdx), [REST quickstart](https://www.socialfetch.dev/docs/quickstart.mdx).

## Hosted MCP

Server URL: `https://api.socialfetch.dev/mcp`

Add that URL to the client's MCP config, restart, and finish the browser OAuth flow. Credits charge to the signed-in account. Endpoint tools bill like REST; `docs_search` and `docs_read` are free.

If the client never opens a browser, send a dashboard `sfk_â€¦` key as `x-api-key` from an env var (same header as REST). Do not put the key in the URL or in `Authorization`. Details: [MCP connection guide](https://www.socialfetch.dev/docs/integrations/mcp.mdx).

Cursor example (project or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "socialfetch": {
      "url": "https://api.socialfetch.dev/mcp"
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http socialfetch https://api.socialfetch.dev/mcp
```

Then `/mcp` â†’ authenticate Social Fetch.

**Workflow when MCP is connected:**

1. Prefer the most specific typed tool once you know platform + resource (e.g. `tiktok_profile_get`).
2. If unsure: `docs_search` â†’ `docs_read`, or one-shot `nl_ask_post`.
3. After profile lookups, read `lookupStatus` before assuming the account was found.
4. After metered calls, read top-level `meta.creditsCharged` and `meta.requestId`.
5. Call `billing_balance_get` before large batches.

Do not commit a plaintext API key. Prefer OAuth; if the client cannot complete OAuth, interpolate `x-api-key` from an env var.

## POST /v1/ask (natural-language routing)

Use when you do not yet know which typed endpoint to call.

- **REST:** `POST https://api.socialfetch.dev/v1/ask` with JSON `{ "query": "â€¦" }` and `x-api-key`
- **MCP:** tool `nl_ask_post` with the same idea

Routing costs **0 credits**. The nested lookup bills normally. Read `data.routedOperation` (or equivalent) and switch to that typed route/tool for repeat calls.

Requires an API key (REST) or OAuth / API key (MCP). Not available as anonymous x402-only.

## Get an API key (REST / SDK)

1. Sign up / sign in at https://app.socialfetch.dev
2. Create a key at https://app.socialfetch.dev/api-keys (`sfk_â€¦` prefix)
3. Send `x-api-key: sfk_â€¦` on `/v1/**` requests
4. Smoke-test with `GET /v1/whoami` (free), then a real lookup

New accounts get free starter credits; see Credits docs for pack vs subscription rules.

TypeScript production path: `@socialfetch/sdk`, same routes as REST.

## Credits (agent-relevant)

- Metered lookups bill on completed lookup attempts, including `not_found` / `private` on HTTP 200.
- `lookup_failed` and `503 temporarily_unavailable` are not charged, so retry with backoff.
- `whoami`, `balance`, and docs MCP tools are free.
- No published RPS cap on paid metered routes; practical limit is credit balance. Concurrency is capped at 200 requests in flight per workspace.
- Pre-send validation errors (bad params) cost nothing.

## Response envelope (always)

Success shape:

```json
{
  "data": { "lookupStatus": "found" },
  "meta": {
    "requestId": "req_â€¦",
    "creditsCharged": 1,
    "version": "v1"
  }
}
```

Failure shape uses `{ error }` with a typed `error.code` plus `error.requestId`. Parse codes; do not string-match HTML.

## Scope limits

Public content only. Not for private accounts, login-gated data, or streaming firehoses. For scheduled watches that deliver a signed webhook when something new posts, see `/monitoring` and `/docs/monitors/quickstart`. Credits, API keys and billing belong to a workspace; a workspace can have several members (see https://www.socialfetch.dev/docs/teams.mdx).

## When stuck

1. Re-fetch `/llms.txt` and the specific route page, and do not guess.
2. MCP: `docs_search` then `docs_read`.
3. Check [Errors](https://www.socialfetch.dev/docs/errors.mdx) for `lookupStatus` vs HTTP status.
4. Include `meta.requestId` from a successful response or `error.requestId` from a failure when asking the user to contact support.
