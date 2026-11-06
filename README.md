# Meta Ads MCP

A Model Context Protocol (MCP) server that lets AI assistants (Claude, ChatGPT, Gemini, Cursor, Perplexity, or any MCP client) run Meta Ads end to end on Facebook and Instagram. 92 typed tools with full write access, built by a Meta Tech Partner, approval-gated writes, and 13 more ad and measurement platforms in the same session. 630+ tools across 14 platforms in total.

**Also known as a Facebook Ads MCP.** Meta owns Facebook and Instagram, and its ads API covers both surfaces from one connection. If you searched for a Facebook Ads MCP, this is the same product.

**Hosted at [paidsync.ai](https://paidsync.ai). Free plan: 100 tasks a month, no card required.**

[![MCP](https://img.shields.io/badge/MCP-server-black?logo=anthropic&logoColor=white)](https://modelcontextprotocol.io)
[![Hosted](https://img.shields.io/badge/hosted-paidsync.ai-0077B6)](https://paidsync.ai/meta-ads-mcp)
[![Free plan](https://img.shields.io/badge/free%20plan-100%20tasks%2Fmo-7CB518)](https://paidsync.ai/signup?plan=free)
[![Meta Tech Partner](https://img.shields.io/badge/Meta-Tech%20Partner-1877F2)](https://paidsync.ai/meta-ads-mcp)
[![License](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

## What this is

PaidSync's Meta Ads MCP surface, exposed to any AI assistant that speaks the Model Context Protocol. The full product page lives at [paidsync.ai/meta-ads-mcp](https://paidsync.ai/meta-ads-mcp). This repository is the developer entry point.

Three properties that set this Meta Ads MCP apart from Meta's own reference connector and every current community option:

1. **92 Meta tools with full write access.** Campaign duplication (`duplicate_fb_campaign`), Advantage+ audience expansion, DCO creatives via `create_fb_dco_ad`, image and video uploads with `validate_fb_ad_assets` pre-publish checks, custom, lookalike, and engagement audiences, automated rules, pixels, custom conversions, billing transactions, and performance reporting with breakdowns by placement, device, country, age, gender, and time.
2. **Deeper write surface than Meta's official connector.** Meta's first-party Ads AI Connector covers reporting, campaign management, catalog management, and signal diagnostics. PaidSync's Meta surface is 92 tools including duplication, DCO creatives, dayparting, and automated rules. Both can run side by side in the same MCP client.
3. **13 more platforms in the same session.** Google Ads (158 tools), LinkedIn (34), TikTok (24), GA4 (26), GTM (39), Search Console (6), Merchant Center (16), plus Microsoft, Snapchat, Reddit, Pinterest, X Ads, and ChatGPT Ads. Cross-platform attribution and reporting land in one conversation, not four tabs.

## Getting started (hosted, recommended)

### Claude Desktop

```json
{
  "mcpServers": {
    "paidsync": {
      "url": "https://mcp.paidsync.ai/mcp"
    }
  }
}
```

No API key is needed: sign in when your client asks. Start free at [paidsync.ai/signup](https://paidsync.ai/signup?plan=free).

### claude.ai (web), ChatGPT, Gemini, Cursor, Windsurf, Perplexity

Add a custom MCP integration with the same URL. Setup guides:
- [Connect Meta Ads to Claude](https://paidsync.ai/blog/connect-meta-ads-to-claude)
- [Connect Meta Ads to ChatGPT](https://paidsync.ai/blog/connect-meta-ads-to-chatgpt)
- [Connect Meta Ads to Gemini](https://paidsync.ai/blog/connect-meta-ads-to-gemini)
- [Connect Meta Ads to Perplexity](https://paidsync.ai/blog/connect-meta-ads-to-perplexity)
- [Connect Meta Ads to Copilot](https://paidsync.ai/blog/connect-meta-ads-to-copilot)

## First call

```
paidsync_context({ include_tools: ['meta_ads'] })
paidsync_exec({ tool: 'get_fb_campaign_performance', args: { date_range: 'last_7_days' } })
```

## Examples

Copy-pasteable configs and prompts live in [examples/](./examples):

- [claude_desktop_config.json](./examples/claude_desktop_config.json), Claude Desktop
- [claude_code.md](./examples/claude_code.md), Claude Code CLI, the exact `claude mcp add` command and how to verify it
- [cursor_mcp.json](./examples/cursor_mcp.json), Cursor
- [windsurf_mcp_config.json](./examples/windsurf_mcp_config.json), Windsurf
- [prompts.md](./examples/prompts.md), real Meta Ads prompts you can paste straight into chat

Installing this for someone else as an AI agent? Follow [llms-install.md](./llms-install.md).

## Tools by category

| Category | Named tools |
|---|---|
| Account and identity | `connect_facebook_ads`, `list_fb_ad_accounts`, `set_fb_ad_account`, `list_fb_pages`, `list_fb_instagram_accounts` |
| Campaign lifecycle | `list_fb_campaigns`, `create_fb_campaign`, `update_fb_campaign`, `duplicate_fb_campaign`, `pause_fb_campaign`, `enable_fb_campaign`, `delete_fb_campaign` |
| Ad sets, budgets, schedules | `list_fb_adsets`, `create_fb_adset`, `update_fb_adset`, `update_fb_adset_budget`, `set_fb_adset_schedule`, `pause_fb_adset`, `enable_fb_adset` |
| Ads | `list_fb_ads`, `create_fb_ad`, `update_fb_ad`, `pause_fb_ad`, `enable_fb_ad` |
| Creative production | `upload_fb_ad_image`, `upload_fb_ad_video`, `create_fb_creative`, `create_fb_dco_ad`, `validate_fb_ad_assets` |
| Audiences and targeting | `create_fb_custom_audience`, `create_fb_lookalike_audience`, `create_fb_engagement_audience`, `search_fb_interests`, `get_fb_audience_insights` |
| Automated rules | `create_fb_automated_rule` |
| Reporting and pacing | `get_fb_performance`, `get_fb_campaign_performance`, `get_fb_adset_performance`, `get_fb_ad_performance`, `get_fb_performance_by_placement`, `get_fb_performance_by_device`, `get_fb_performance_by_country`, `get_fb_performance_by_age_gender`, `get_fb_performance_by_time`, `get_fb_budget_pacing` |
| Signals and billing | `list_fb_pixels`, `get_fb_pixel_events`, `list_fb_custom_conversions`, `get_fb_billing_transactions` |

Full live catalog at `paidsync_context({ include_tools: ['meta_ads'] })`.

## Pricing

| Plan | Price | Tasks | Notes |
|---|---|---|---|
| Free | $0/mo | 100 | No card required, all 14 platforms |
| Pro | From $99/mo | Up to 6,000 | Solo operators and small teams |
| Team | From $249/mo | 10,000 (up to 20 seats) | Agencies and in-house teams |
| Done For You | Custom | Managed | PaidSync runs the accounts |

## Safety model

- Approval-gated. Every write is a proposal shown in chat before it applies.
- Dry-run previews on most mutations.
- Destructive-write second confirmation required.
- Revocable sessions from the PaidSync connect panel.

## Compared with Meta's official Ads MCP

| | PaidSync | Meta official Ads AI Connector |
|---|---|---|
| Built by | PaidSync, Meta Tech Partner | Meta, first party |
| Meta coverage | 92 tools, full write access | Reporting, campaign management, catalog management, signal diagnostics |
| Platform scope | 14 (Google, Meta, LinkedIn, TikTok, X Ads, GA4, GTM, GSC, and more) | Meta only |
| Campaign duplication | Yes, `duplicate_fb_campaign` (paused) | Campaign create and edit |
| DCO creatives | Yes | Ad creation via natural language |
| Automated rules | Yes | Not named in the capability areas Meta describes |
| Catalog management | Not in Meta tool set | Yes, named capability |
| Measurement stack (GA4, GTM, GSC) | Yes, same session | No |
| Price | Free $0 (100 tasks), Pro from $99/mo | See Meta's own connector documentation |

The Meta column lists capability areas rather than a tool count, because Meta ships continuously and any count printed here would go stale without warning. Check Meta's own connector documentation for current coverage, and open an issue if this table drifts.

Full comparison at [paidsync.ai/vs/meta-mcp](https://paidsync.ai/vs/meta-mcp) and [paidsync.ai/vs/pipeboard](https://paidsync.ai/vs/pipeboard).

## License

MIT. See [LICENSE](./LICENSE).

## Links

- Product page: [paidsync.ai/meta-ads-mcp](https://paidsync.ai/meta-ads-mcp)
- MCP server overview: [paidsync.ai/mcp-server](https://paidsync.ai/mcp-server)
- Category guide: [Best MCP for Meta Ads in 2026](https://paidsync.ai/blog/best-mcp-for-meta-ads)
- Meta bulk operations reference: [paidsync.ai/docs/meta-bulk-operations](https://paidsync.ai/docs/meta-bulk-operations)
- Support: support@paidsync.ai
- Contributing: [CONTRIBUTING.md](./CONTRIBUTING.md)

Built by [Ahmed Ashraf](https://paidsync.ai/about/ahmed-ashraf), $500M+ in managed ad spend.
