# PostAgent

![PostAgent](assets/social-preview.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/GAUSS-TPAC/PostAgent)](https://github.com/GAUSS-TPAC/PostAgent/releases)
![MCP](https://img.shields.io/badge/MCP-server-6e56cf)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776ab)
![Claude Desktop](https://img.shields.io/badge/Claude%20Desktop-supported-d97757)
![Claude Code](https://img.shields.io/badge/Claude%20Code-supported-d97757)

A conversational **LinkedIn publishing agent**. You write the post with your AI assistant; PostAgent publishes it now or schedules it, and a serverless scheduler posts it on time, **even when your computer is off**.

- **MCP server** with 5 tools for Claude Desktop, Claude Code, Cursor or any MCP client.
- **Serverless scheduling**: the queue is a folder of JSON files in git, published by GitHub Actions. No database, no VPS, $0.
- **On time**: a Cloudflare Worker triggers the workflow every 15 minutes, because GitHub cron alone drifts by hours (measured: 12 runs in 40 h instead of 160).
- **Official LinkedIn API only**: no scraping, no browser automation.

## Example

> **You:** Turn my notes on the hackathon into a LinkedIn post and schedule it for Tuesday 9 am, public.
>
> **Assistant:** *(drafts the post, you edit it together)* … Scheduled with `schedule_post` → `queue/2026-11-03T0900.json`, pushed to GitHub. It will go out at 09:00 (UTC+1).

```
 you + assistant ──► MCP tools ──► queue/ (git) ──► GitHub Actions ──► LinkedIn
                        │                                ▲
                        └──── publish_now ───────────────┘ (direct)
```

## MCP tools

| Tool | What it does |
|---|---|
| `publish_now(text, visibility)` | Publishes immediately (`PUBLIC` or `CONNECTIONS`) |
| `schedule_post(text, scheduled_at, visibility)` | Writes the post to `queue/` and pushes it; ISO 8601 date with timezone required |
| `list_queue()` | Scheduled, in-progress, stale and recently published posts |
| `cancel_post(file)` | Cancels a scheduled post |
| `auth_status()` | Token expiry and whether the GitHub secret is in sync |

Safety rules are built into the tools: visibility is never guessed, a post with a `warning` is never retried (no public duplicates), and a run that fails mid-publication stops for human review.

## Quick start

```bash
git clone https://github.com/GAUSS-TPAC/PostAgent.git && cd PostAgent
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-mcp.txt
cp .env.example .env     # LinkedIn app Client ID + Client Secret (linkedin.com/developers)
python auth.py           # opens the browser, saves token.json (valid 2 months)
```

Then register the server in your MCP client. For Claude Code, the repo already ships a `.mcp.json`; for Claude Desktop add:

```json
{
  "mcpServers": {
    "post-agent": {
      "command": "/absolute/path/to/PostAgent/.venv/bin/python",
      "args": ["/absolute/path/to/PostAgent/mcp_server.py"],
      "env": { "POSTAGENT_LIVE": "1" }
    }
  }
}
```

### Scheduled publishing (optional)

1. Fork or push the repo to your GitHub account.
2. Add the `LINKEDIN_ACCESS_TOKEN` and `LINKEDIN_PERSON_URN` repository secrets (values from `token.json`).
3. Optional, for punctual posts: deploy the Cloudflare Worker in [`clock/`](clock/README.md); its CI workflow handles the deployment.

## How it works

`linkedin.py` is a stateless core shared by both entry points: `mcp_server.py` (conversation) and `publisher.py` (GitHub Actions). A post moves from `queue/` to `publishing/` **before** the API call, then to `published/` with its LinkedIn id; a failure leaves it in `publishing/` for a human decision instead of retrying blindly.

Full documentation (in French): [user guide](files/GUIDE.md) · [architecture and design decisions](files/ARCHITECTURE.md) · [specification](files/SPEC.md) · [tests](files/TESTING.md) · [roadmap](files/ROADMAP.md).

## Security

`.env` and `token.json` are git-ignored and must never be committed: the token can post on your behalf for two months. GitHub Actions reads it from encrypted repository secrets.

## Contributing

Issues and pull requests are welcome, for example automatic token refresh, image posts, or other networks. If PostAgent is useful to you, a ⭐ helps others find it.

## License

[MIT](LICENSE) © GAUSS-TPAC
