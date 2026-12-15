# Xpeli Remote MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/xpeli-dev/xpeli-mcp)
[![M8ven Score](https://m8ven.ai/badge/mcp/xpeli-dev-xpeli-mcp-2uvtke?v=7c0d3bf87aba709503873e0b0e210047)](https://m8ven.ai/mcp/xpeli-dev-xpeli-mcp-2uvtke?s=readme)

Hosted **Streamable HTTP MCP Server** (`https://xpeli.com/mcp`) for [Xpeli](https://xpeli.com) — let AI agents (**Antigravity**, **Claude Code**, **Cursor**, **OpenAI Codex CLI**) inspect saved clickable organic X (Twitter) Video Website Cards and schedule zero-credit A/B caption campaigns safely with **$0 X ad spend** and zero password sharing.

- **Remote Endpoint**: `https://xpeli.com/mcp`
- **Transport**: Stateless Streamable HTTP (MCP protocol `2025-03-26`)
- **Authentication**: Bearer Personal API Key (`xpl_live_...`) generated in [Xpeli Workspace -> API & MCP](https://xpeli.com/integrations)
- **Plans**: Included on Creator ($29/mo) and Pro ($69/mo)
- **Full Guide**: [How to Automate Clickable X Video Cards with Xpeli MCP](https://xpeli.com/guides/automate-x-video-cards-with-mcp)

---

## Quick Connect (1-Click Agent Prompt)

Paste this prompt into **Antigravity**, **Claude Code**, **Cursor**, or **Codex** (replace `YOUR_XPELI_API_KEY` with your key from `https://xpeli.com/integrations`):

> Connect the Xpeli Remote MCP server (`xpeli`) using Streamable HTTP at `https://xpeli.com/mcp` with header `Authorization: Bearer YOUR_XPELI_API_KEY`. Add it to your active MCP config without removing existing servers, then call `get_workspace_status` and `list_saved_videos` to verify the connection.

### Manual Client Config

**Claude Code**
```bash
claude mcp add --transport http xpeli https://xpeli.com/mcp \
  --header "Authorization: Bearer YOUR_XPELI_API_KEY"
```

**Antigravity (`mcp_config.json`)**
```json
{
  "mcpServers": {
    "xpeli": {
      "serverUrl": "https://xpeli.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_XPELI_API_KEY"
      }
    }
  }
}
```

**Cursor (`~/.cursor/mcp.json`)**
```json
{
  "mcpServers": {
    "xpeli": {
      "url": "https://xpeli.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_XPELI_API_KEY"
      }
    }
  }
}
```

**OpenAI Codex CLI**
```bash
export XPELI_MCP_TOKEN="YOUR_XPELI_API_KEY"
codex mcp add xpeli --url https://xpeli.com/mcp --bearer-token-env-var XPELI_MCP_TOKEN
```

---

## Included Tools, Resources & Prompts

### 7 Tools
| Tool | Mode | Purpose |
| :--- | :--- | :--- |
| `get_workspace_status` | Read | Check active plan, credit balance, daily caps, and Cloud Connector readiness |
| `list_accounts` | Read | List connected X accounts with remaining daily UTC post quota |
| `list_saved_videos` | Read | Browse ready clickable Video Website Cards for 0-credit reuse |
| `publish_or_schedule_video` | Publish | Reuse a saved video card with a fresh caption (0 credits); supports `dryRun: true` and `idempotencyKey` |
| `list_posts` | Read | Inspect scheduled, publishing, published, or failed posts with live X URLs |
| `cancel_post` | Write | Cancel a pending scheduled post before it goes live |
| `retry_post` | Write | Retry a failed cloud post without consuming extra credits |

### 2 Resources & 2 Prompts
- `xpeli://docs/workflow` — Best practices and X card rules
- `xpeli://workspace/summary` — Live workspace snapshot
- `ab_test_video_hooks` — Multi-angle organic caption A/B testing workflow
- `weekly_schedule_plan` — 7-day reusable clickable video calendar generator

---

## Built-In AI Safety Guardrails

- **Instant Read-only Kill Switch**: Toggle off `Allow publish` per API key at [xpeli.com/integrations](https://xpeli.com/integrations) to block all publish/write calls immediately while keeping read tools active.
- **Dry-Run Preflight (`dryRun: true`)**: Validate quotas, duplicate checks, and caption rules before scheduling anything live.
- **24-Hour Exact Duplicate Caption Block**: Prevents runaway agent loops from posting identical captions twice to the same X account within 24 hours.
- **Idempotency Keys (`idempotencyKey`)**: Safe retries on network hiccups never create duplicate posts.
- **Native X Hygiene**: Automatic raw `http(s)://` URL rejection in captions, domain blocklist enforcement, 5-minute spacing, and daily caps.

---

## Links

- Website: https://xpeli.com
- MCP Setup Guide: https://xpeli.com/guides/automate-x-video-cards-with-mcp
- Workspace API & MCP: https://xpeli.com/integrations
- Support: support@xpeli.com
## Special Offer for MCP & AI Agent Users

Connecting Xpeli MCP from Antigravity, Claude Code, Cursor, or Codex? Use code **`MCP25`** at [xpeli.com/?promo=MCP25](https://xpeli.com/?promo=MCP25) for **25% off your first 3 months** on **Creator** or **Pro** plans (Remote MCP Server included).
