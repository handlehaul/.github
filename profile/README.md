<a href="https://handlehaul.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/handlehaul/.github/main/.github/assets/logo-on-dark.png"><img src="https://raw.githubusercontent.com/handlehaul/.github/main/.github/assets/logo.png" alt="HandleHaul" width="233" height="48"></picture></a>

# HandleHaul

**Give us a handle, we haul back the data.** HandleHaul is an API for public Instagram and TikTok data: profiles, followers and following in Instagram's real newest-first order, posts, reels, stories, comments, hashtags, sounds, search and TikTok transcripts. One API key, cursor pagination, clean JSON.

- **1 credit per successful call.** Failed calls and cache hits are free. [Pricing](https://handlehaul.com/pricing)
- **Built for apps and AI agents.** REST, OpenAPI 3.1 and a hosted MCP server for Claude, Cursor, VS Code and more.
- **Public data only.** Private accounts are never reachable.

[Website](https://handlehaul.com) · [Docs](https://api.handlehaul.com/docs) · [Pricing](https://handlehaul.com/pricing) · [Status](https://api.handlehaul.com/status)

## Repositories

| Repository | What it is |
|---|---|
| [handlehaul-js](https://github.com/handlehaul/handlehaul-js) | JavaScript / TypeScript SDK |
| [handlehaul-python](https://github.com/handlehaul/handlehaul-python) | Python SDK |
| [handlehaul-mcp](https://github.com/handlehaul/handlehaul-mcp) | Hosted MCP server: setup for Claude, Cursor, VS Code, Windsurf, n8n |
| [handlehaul-skill](https://github.com/handlehaul/handlehaul-skill) | Agent Skill that teaches Claude which endpoint answers which question |

## Start

```bash
curl "https://api.handlehaul.com/v1/instagram/users/natgeo/following" \
  -H "X-Api-Key: $HANDLEHAUL_API_KEY"
```

Get a key at [api.handlehaul.com/signup](https://api.handlehaul.com/signup). A `kd_test_` key returns sample data at no cost.

---

HandleHaul is operated by Oxynlabs, LLC. Questions: support@handlehaul.com. Security reports: see [SECURITY.md](https://github.com/handlehaul/.github/blob/main/SECURITY.md).
