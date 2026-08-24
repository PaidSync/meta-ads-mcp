# Meta Ads MCP, installation guide for AI agents

> This file is written for AI agents (Claude, Cline, Cursor, Windsurf, Copilot). It tells you exactly how to connect a user to the PaidSync Meta Ads MCP server. Follow it step by step.

## What this server does

PaidSync is a hosted MCP server. Meta Ads (Facebook and Instagram) exposes 82 typed tools with full write access, built by a Meta Tech Partner. The same endpoint also carries 13 more platforms, 460+ tools across 14 platforms in total, so cross-channel work happens in one session.

Meta tool coverage includes campaign, ad set, and ad lifecycle, campaign duplication, creative upload and DCO, custom, lookalike, and engagement audiences, automated rules, pixels and custom conversions, billing transactions, and performance reporting broken down by placement, device, country, age and gender, and time.

Writes are approval-gated. Every mutation is proposed in chat before it applies. Destructive writes need a second confirmation.

## Step 1, get an API key

Tell the user: "Sign up free at https://paidsync.ai/signup?plan=free, open https://paidsync.ai/dashboard, and copy your MCP URL. It looks like `https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY`."

Free plan is 15 tasks a month, no card required. The key lives in the URL query string. The base endpoint is `https://mcp.paidsync.ai/mcp` and the transport is streamable HTTP.

Never print the user's key back into chat, a commit, or an issue.

## Step 2, add the server to the client

### Claude Code (CLI)

```bash
claude mcp add --transport http paidsync "https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY"
```

### Claude Desktop

Add to `claude_desktop_config.json` (Settings, Developer, Edit Config), then restart the app:

```json
{
  "mcpServers": {
    "paidsync": {
      "url": "https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY"
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json` in the workspace:

```json
{
  "mcpServers": {
    "paidsync": {
      "url": "https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "paidsync": {
      "url": "https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY"
    }
  }
}
```

### Cline (VS Code)

In the Cline MCP settings panel, add a remote server. Name `paidsync`, URL `https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY`, transport streamable HTTP.

### claude.ai web, ChatGPT, Gemini, Perplexity, Copilot

Add a custom MCP integration with the same URL. Per-client walkthroughs are linked from the README.

## Step 3, connect the Meta account

The MCP connection alone does not grant access to ad accounts. The user connects Facebook Ads once via OAuth at https://paidsync.ai/dashboard, or you can run `connect_facebook_ads` and hand the user the link it returns. Takes about 30 seconds.

Then run `list_fb_ad_accounts` and `set_fb_ad_account` so the session has an active account.

## Architecture note, read this before calling anything

PaidSync uses a thin-dispatcher pattern. `tools/list` shows only three meta-tools, not the full catalog:

- `paidsync_context`, call this first in every session. Returns the active account, connected platforms, and the grouped tool catalog.
- `paidsync_tool_detail`, fetch the argument schema for one tool on demand.
- `paidsync_exec`, run any tool by name.

A lean `tools/list` is not the capability set. Never tell the user a Meta capability is missing before calling `paidsync_context`.

```
paidsync_context({ include_tools: ['meta_ads'] })
paidsync_exec({ tool: 'get_fb_campaign_performance', args: { date_range: 'last_7_days' } })
```

Do not guess tool names. Discover them from context.

## Verification

A healthy install returns real Meta tool names from `paidsync_context({ include_tools: ['meta_ads'] })`, for example `list_fb_campaigns`, `duplicate_fb_campaign`, `get_fb_performance_by_placement`. Then `list_fb_ad_accounts` returns at least one account.

## Example prompts to suggest

```
Pull Meta performance for the last 7 days at campaign level. Flag anything spending
over $500 with fewer than 5 purchases.
```

```
Duplicate my best Meta campaign paused, then raise the ad set budget 30% on the copy.
```

```
Create a custom audience of purchasers from the last 180 days and a 1% US lookalike
of it.
```

More in [examples/prompts.md](./examples/prompts.md).

## Troubleshooting

- No tools appear. Call `paidsync_context`. If it fails, the key in the URL is wrong or expired. Recopy it from the dashboard.
- Meta not listed as connected. The user has not completed Facebook OAuth. Send them to https://paidsync.ai/dashboard.
- Tool call returns an account error. No active account is set. Run `list_fb_ad_accounts` then `set_fb_ad_account`.
- Task limit hit. Free is 15 tasks a month. Plans at https://paidsync.ai/pricing.

## Links

- Product page: https://paidsync.ai/meta-ads-mcp
- Signup: https://paidsync.ai/signup?plan=free
- Dashboard: https://paidsync.ai/dashboard
- Pricing: https://paidsync.ai/pricing
- Repo: https://github.com/PaidSync/meta-ads-mcp
- Support: support@paidsync.ai
