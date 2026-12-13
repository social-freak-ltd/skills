# Social Fetch skills

Skills that teach coding agents how to use Social Fetch correctly. Social Fetch is a public social data API with a hosted MCP server at `https://api.socialfetch.dev/mcp`.

## Install

Install every skill in this repo:

```
npx skills add social-freak-ltd/skills
```

Or install one skill:

```
npx skills add social-freak-ltd/skills --skill socialfetch
npx skills add social-freak-ltd/skills --skill social-research
npx skills add social-freak-ltd/skills --skill reddit-research
npx skills add social-freak-ltd/skills --skill youtube-transcripts
npx skills add social-freak-ltd/skills --skill tiktok-trends
npx skills add social-freak-ltd/skills --skill instagram-intelligence
npx skills add social-freak-ltd/skills --skill linkedin-b2b
```

The `socialfetch` skill is also published at https://www.socialfetch.dev/skill.md, and the install docs are at https://www.socialfetch.dev/docs/integrations/skills.

## Skills

| Skill | What it does | Primary platforms |
| --- | --- | --- |
| [`socialfetch`](./skills/socialfetch/SKILL.md) | Onboards coding agents to Social Fetch: read the live docs before calling anything, use only listed routes, and keep API keys out of client code and public repos. Covers the hosted MCP server, the REST API and the TypeScript SDK. | All platforms |
| [`social-research`](./skills/social-research/SKILL.md) | Cross-platform last-30-days topic, trend and brand research with AI sentiment and complaint labels | Reddit, X, TikTok, YouTube, Instagram, LinkedIn, Threads |
| [`reddit-research`](./skills/reddit-research/SKILL.md) | Subreddit discovery, thread mining, sentiment and competitor mention extraction | Reddit |
| [`youtube-transcripts`](./skills/youtube-transcripts/SKILL.md) | YouTube video transcripts, channel audits and outlier video discovery | YouTube |
| [`tiktok-trends`](./skills/tiktok-trends/SKILL.md) | TikTok creator vetting, viral video, hashtag, ad library and transcript research | TikTok |
| [`instagram-intelligence`](./skills/instagram-intelligence/SKILL.md) | Public Instagram profile analytics, Reels, posts, transcripts and comments (no Meta Graph API) | Instagram |
| [`linkedin-b2b`](./skills/linkedin-b2b/SKILL.md) | Public LinkedIn companies, executive profiles, posts, jobs and Ad Library research | LinkedIn |

## Connect the hosted MCP server

```bash
claude mcp add --transport http socialfetch https://api.socialfetch.dev/mcp
```

Setup for other clients is in the [hosted MCP guide](https://www.socialfetch.dev/mcp).

Prefer REST or code? Use the official SDKs with `x-api-key: sfk_...`:
- **TypeScript:** `npm install @socialfetch/sdk` ([GitHub](https://github.com/social-freak-ltd/socialfetch-sdk))
- **Python:** `pip install socialfetch` ([PyPI](https://pypi.org/project/socialfetch/))

## Pricing and free credits

Start with **100 free credits (no credit card required)**, plus **250 bonus credits** when you save a card before your first purchase. Every response includes `meta.creditsCharged` and `meta.requestId`.

- **Pay-as-you-go (non-expiring):** $14 (1k), $29 (5k), $59 (25k), $379 (230k, $1.64/1k)
- **Monthly plans:** $29/mo (18k), $79/mo (50k), $225/mo (150k). From $1.35/1k on the Scale annual plan.
- Current prices: https://www.socialfetch.dev/pricing

## Links

- **Website and free API key:** <https://www.socialfetch.dev>
- **Hosted MCP guide:** <https://www.socialfetch.dev/mcp>
- **API docs:** <https://www.socialfetch.dev/docs>
- **TypeScript SDK:** <https://github.com/social-freak-ltd/socialfetch-sdk>
- **Python SDK:** <https://pypi.org/project/socialfetch/>
- **License:** MIT

## Support

Questions go to support@socialfetch.dev.
