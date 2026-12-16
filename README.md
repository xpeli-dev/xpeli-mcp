# Xpeli Remote MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/xpeli-dev/xpeli-mcp)
[![M8ven Score](https://m8ven.ai/badge/mcp/xpeli-dev-xpeli-mcp-2uvtke?v=7c0d3bf87aba709503873e0b0e210047)](https://m8ven.ai/mcp/xpeli-dev-xpeli-mcp-2uvtke?s=readme)
[![com.xpeli/mcp on Glama](https://glama.ai/mcp/connectors/com.xpeli/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.xpeli/mcp)

Hosted **Streamable HTTP MCP Server** (`https://xpeli.com/mcp`) for [Xpeli](https://xpeli.com) — AI Campaign Ops for clickable organic X (Twitter) Video Website Cards (**$0 X ad spend**, **0-credit saved video reuse**, zero password sharing).

- **Remote Endpoint**: `https://xpeli.com/mcp`
- **Overview & Copyable Configs**: [https://xpeli.com/mcp-server](https://xpeli.com/mcp-server)
- **Transport**: Stateless Streamable HTTP (MCP protocol `2025-03-26`)
- **Free Public Mode (No API Key)**: 4 X video, caption, UTM, and ROI tools work immediately with no `Authorization` header
- **Workspace Mode (Creator $19/mo & Pro $39/mo)**: 12 authenticated tools via Bearer Personal API Key (`xpl_live_...`) generated in [Xpeli Workspace -> API & MCP](https://xpeli.com/integrations)
- **Server Card**: `https://xpeli.com/.well-known/mcp/server-card.json`
- **Setup Guide**: [Plan Clickable X Video Campaigns with Xpeli MCP](https://xpeli.com/guides/automate-x-video-cards-with-mcp)

---

## Quick Connect

### Option A — Free Public Tools (No API Key Needed)

**Claude Code**
```bash
claude mcp add --transport http xpeli https://xpeli.com/mcp
```

**Cursor / Windsurf (`mcp.json`)**
```json
{
  "mcpServers": {
    "xpeli": {
      "url": "https://xpeli.com/mcp"
    }
  }
}
```

### Option B — Full Workspace Access (Creator & Pro)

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

## Included Tools, Resources & Prompts (v1.1.0)

### 4 Free Public Tools (No API Key Required)
| Tool | Auth | Purpose |
| :--- | :--- | :--- |
| `check_x_video_specs` | Free · No key | Validate codec, container, resolution, bit depth, HDR, duration, and file size against X 2026 Video Website Card rules — returns an exact FFmpeg conversion command if fixes are needed |
| `audit_x_caption` | Free · No key | Score an organic X caption, card headline, and destination URL for raw-link penalties, mobile Show more fold, and headline truncation |
| `build_utm_destination` | Free · No key | Build a validated UTM-tagged destination URL while confirming the clean display host shown beneath the X card |
| `estimate_clickable_video_roi` | Free · No key | Estimate monthly clicks, equivalent X Ads spend saved ($0 ad spend), 0-credit video card reuse math, and X video format tradeoffs |

### 12 Authenticated Workspace Tools (Creator & Pro)
| Tool | Scope | Purpose |
| :--- | :--- | :--- |
| `get_workspace_status` | Read | Check active plan, credit balance, API key scope (read-only or draft-write), connected accounts, and synced draft count |
| `get_device_status` | Read | Check if desktop Chrome is recently online, which X profile is signed in, local Chrome schedules, and drafts awaiting review |
| `list_accounts` | Read | List connected X accounts with daily UTC caps and remaining post quota |
| `list_saved_videos` | Read | Browse ready clickable Video Website Cards reusable for 0 extra credits |
| `list_posts` | Read | Inspect scheduled, published, or failed posts with live X URLs, public views/engagement, and `isTopHook` flags |
| `get_top_hooks` | Read | Rank top-performing hooks over 7–90 days by views, engagement & bookmark rate, per-card A/B lift, and spot under-reused 0-credit cards |
| `list_drafts` | Read | List synced drafts and AI-planned campaigns waiting for review in Composer |
| `validate_post` | Read | Pre-check one caption, saved card, and UTC slot against spacing, duplicates, and daily caps |
| `plan_weekly_campaign` | Draft write (opt-in) | Validate 1–14 reusable posts atomically (supports `dryRun: true` on read-only keys) and save as synced campaign drafts |
| `create_draft` | Draft write (opt-in) | Save one metadata-only draft bound to an explicit connected X account (never uploads video bytes) |
| `update_draft` | Draft write (opt-in) | Refine caption, headline, destination URL, proposed time, or campaign label on an existing draft |
| `delete_draft` | Draft write (opt-in) | Remove an unused synced draft without touching live or scheduled X posts |

### 3 Resources & 3 Prompts
- `xpeli://docs/workflow` *(Public)* — Xpeli MCP workflow and caption playbook
- `xpeli://docs/x-video-specs` *(Public)* — X 2026 clickable video technical specifications
- `xpeli://workspace/summary` *(Authenticated)* — Live workspace snapshot
- `optimize_clickable_x_post` *(Public)* — Audit caption reach and build clean UTM destination links
- `ab_test_video_hooks` — Multi-angle organic caption A/B testing workflow
- `weekly_schedule_plan` — 7-day reusable clickable video calendar generator

---

## Built-In AI Safety Guardrails

- **Zero Unattended Publishing**: API keys can never publish live posts on X, upload video bytes, cancel live schedules, or spend credits.
- **Separate Draft Write Consent**: Every key starts read-only; saving drafts via `create_draft`, `plan_weekly_campaign`, `update_draft`, or `delete_draft` requires explicitly toggling **Draft writes** at [xpeli.com/integrations](https://xpeli.com/integrations).
- **1-Click User-Approved Chrome Queueing**: Review AI-planned campaigns in [Composer -> Drafts](https://xpeli.com/composer?tab=drafts) and click **Approve & Queue** to arm local schedules in your own Chrome browser.
- **Native X Hygiene**: Automatic raw `http(s)://` URL rejection in captions, domain blocklist checks, 5-minute spacing, 24-hour exact duplicate protection, and daily UTC caps.

---

## Links

- MCP Server Hub: https://xpeli.com/mcp-server
- Website: https://xpeli.com
- Free X Creator Tools: https://xpeli.com/tools
- MCP Setup Guide: https://xpeli.com/guides/automate-x-video-cards-with-mcp
- Workspace API & MCP: https://xpeli.com/integrations
- Support: support@xpeli.com
