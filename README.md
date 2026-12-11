# Meta Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect Facebook and Instagram ads to Claude, ChatGPT, Cursor, Codex or any MCP client, and let the assistant read your results and make the changes you approve.
This repo documents PaidSync's hosted Meta Ads MCP server: 92 Meta tools (53 read, 36 write, 3 for the connection) on one address, `https://mcp.paidsync.ai/mcp`, with no Meta developer app and nothing to host. Free for 100 tasks a month with no card. This repo holds the setup, configs and examples; the server source is not published here.

## Quickstart

The server address is the same for every client.

```
https://mcp.paidsync.ai/mcp
```

There is no API key in the address and nothing to install or host. Each client signs you in to PaidSync with OAuth the first time it calls the server. New to PaidSync? Signing in with Google creates the account; for email and password, sign up at [paidsync.ai/signup](https://paidsync.ai/signup) first.

### Claude (claude.ai and Claude Desktop)

1. Open [PaidSync in the Claude connector directory](https://claude.ai/directory/connectors/paidsync-mcpp) and click Connect. Or open Customize, then Connectors, click `+`, search `PaidSync` and click Connect.
2. Sign in to PaidSync and press Approve.
3. On a client with no directory, add a custom connector with the server address above instead. On a Team or Enterprise plan, an Owner adds it first under Organization settings, then Connectors.

### ChatGPT

1. The PaidSync app is listed in ChatGPT's directory. Open the [PaidSync listing in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc), or open Plugins in the ChatGPT sidebar and search `PaidSync`. The developer is Advanced Technology Labs LLC, the company that operates PaidSync.
2. Click Install plugin and sign in with your PaidSync login.
3. To add it as a custom MCP server instead, use ChatGPT on the web ([OpenAI's guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)): open Plugins, select `+`, then Add custom MCP server. Enter a name and the server address above, choose OAuth, review the risk warning, select Create as a plugin, then install the plugin and start a new chat. Workspace permissions can restrict this.

ChatGPT's app makes Meta changes as well as reports.

### Claude Code

```bash
claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp
```

Then type `/mcp` inside a session, pick `paidsync` and sign in. Add `--scope user` to make it available in every project. To share it with a team, commit a `.mcp.json` at the repo root:

```json
{
  "mcpServers": {
    "paidsync": { "type": "http", "url": "https://mcp.paidsync.ai/mcp" }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "paidsync": { "url": "https://mcp.paidsync.ai/mcp" }
  }
}
```

Open Cursor Settings, then MCP, and sign in when Cursor asks. Windsurf takes the same entry with `serverUrl` in `~/.codeium/windsurf/mcp_config.json`.

### Codex

```bash
codex mcp add paidsync --url https://mcp.paidsync.ai/mcp
codex mcp login paidsync
```

The login opens a browser window for your PaidSync sign-in. The entry lands in `~/.codex/config.toml`, which the Codex CLI, the IDE extension and Codex in the ChatGPT desktop app all read. To have Codex ask before any PaidSync tool that is not read-only, add the last line below to the entry:

```toml
[mcp_servers.paidsync]
url = "https://mcp.paidsync.ai/mcp"
default_tools_approval_mode = "writes"
```

### Then connect your ad account

In any chat, ask "Connect my Meta Ads". The assistant replies with a link to the platform's own sign-in screen, so PaidSync never sees that password. You can also connect from the PaidSync dashboard; both routes use the same PaidSync login.

Ready-made config files are in [`examples/`](./examples).

Setup trouble (sign-in loops, a missing account, 0 tools)? See [TROUBLESHOOTING.md](https://github.com/PaidSync/paidsync-mcp/blob/main/TROUBLESHOOTING.md). What each platform needs on its side (Google Ads, Meta, LinkedIn, GA4): [docs/connect-platforms.md](https://github.com/PaidSync/paidsync-mcp/blob/main/docs/connect-platforms.md).

## Five prompts to try

1. "Show me the last 7 days by campaign, then by placement, and tell me which ad sets are pacing under budget." (`get_fb_performance`, `get_fb_performance_by_placement`, `get_fb_budget_pacing`)
2. "Which ads have a cost per purchase above $60 this week? Preview pausing their ad sets." (`get_fb_ad_performance`, `pause_fb_adset`)
3. "Break down last month's results by age and gender, then by country." (`get_fb_performance_by_age_gender`, `get_fb_performance_by_country`)
4. "Are any of my ads stuck in review or limited? Tell me why." (`get_delivery_issues`)
5. "Is my pixel firing purchase events? Show the last 7 days." (`list_fb_pixels`, `get_fb_pixel_events`)

More in [`examples/prompts.md`](./examples/prompts.md).

## What it can do

- **Read.** Campaign, ad set and ad performance, breakdowns by placement, device, country, age and gender and time, budget pacing, delivery issues, pixel events, custom conversions, lead form counts, account activity and the Meta Ad Library.
- **Change.** Budgets, status, schedules and targeting on campaigns, ad sets and ads; audiences; account spend controls.
- **Create.** Campaigns, ad sets, ads, creatives (image and video uploads), dynamic creative ads, custom, lookalike and engagement audiences, lead forms, automated rules and budget schedules.
- **Accounts.** `list_fb_ad_accounts` and `set_fb_ad_account` keep a Business Manager with several ad accounts from writing to the wrong one.
- **Other platforms.** The same connection reaches 14 platforms and 630+ tools, including Google Ads, LinkedIn, TikTok and GA4. See [PaidSync/paidsync-mcp](https://github.com/PaidSync/paidsync-mcp).

## What it cannot do, or does differently

- Advantage+ creative enhancements (automatic text, music and templates) are not switches in `create_fb_creative`. Advantage+ audience expansion is a parameter on the ad set tools and is on by default.
- Catalogs are read, not built. Catalog sales campaigns and collection creatives are not created by this tool set.
- Spreadsheet-style bulk import is not offered.
- Changes that are hard to undo (pauses, deletions, a budget move of more than 50 percent) wait for an explicit confirmation.

## Checks before changes

These run on the PaidSync server, whatever client you use.

Checks vary by tool. Most campaign creates and updates preview first; some configuration and upload tools apply on the first call.

- **Dry run first.** Most campaign create and update tools return a preview by default (`dry_run`) and change nothing until a second, explicit call. Some Google Analytics, Tag Manager and upload tools have no dry run.
- **Confirmation for hard-to-undo moves.** On the campaign tools, pauses, enables, removals and budget changes refuse to run without `confirm_destructive`.
- **Safe starting state.** New Google Ads and Meta campaigns start paused, and new LinkedIn campaigns start as drafts, unless you ask for them live.
- **Your client's approval.** Claude, ChatGPT, Cursor and Codex can each ask before a tool call. Keep that on for tools that change your account. The server checks above are defaults, not locks, and the assistant can make a live change when you ask it to.
- **Approval cards and Undo** live in the PaidSync web workspace. Over MCP, the approval step is your client's own prompt.
- **Tokens.** Platform tokens are stored encrypted (AES-256-GCM) in Google Cloud in the United States and deleted when you disconnect.

## How it compares with Meta's own server

[Meta's ads MCP overview](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview) says its own ads MCP server is hosted remotely at `https://mcp.facebook.com/ads` and works with any MCP-compatible AI agent, and that it reads reporting and creates and edits campaigns, ad sets and ads (read 11 December 2026). If you only advertise on Meta, start there. PaidSync fits when Meta is one of several channels and you want Google Ads, LinkedIn, GA4, Tag Manager and Search Console in the same connection. Checks vary by tool on PaidSync too: most campaign creates and updates preview first, and some configuration and upload tools apply on the first call.

## FAQ

### How do I connect Meta Ads to Claude?

Add PaidSync from the [Claude connector directory](https://claude.ai/directory/connectors/paidsync-mcpp) (or as a custom connector at `https://mcp.paidsync.ai/mcp`), sign in and press Approve. Then ask "Connect my Meta Ads" and sign in on Facebook's own screen. Ask "List my Meta ad accounts" to check it.

### How do I connect Meta Ads to ChatGPT?

Install PaidSync from Plugins in ChatGPT, sign in, then ask "Connect my Meta Ads". To add it as a custom MCP server instead, follow the ChatGPT steps in the Quickstart above.

### What is the best MCP server for Meta Ads?

It depends on the job. [Meta's own hosted server](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview) is the natural start if Meta is your only channel. PaidSync is built for teams that run Meta next to Google Ads, LinkedIn and other platforms in one connection. Compare the tool lists against the tasks you actually run.

### Do I need a Meta developer app or an access token?

No. You sign in on Meta's own Facebook screen. There is no app to create and no token to paste.

### Is it safe to let an AI change my ads?

You decide how much it can do. Your client (Claude, ChatGPT, Cursor, Codex) can ask before a tool call. On PaidSync, checks vary by tool: most campaign creates and updates preview as a dry run first, campaign pauses and removals need an explicit confirmation, and new Google Ads and Meta campaigns start paused (LinkedIn as drafts). Some configuration and upload tools apply on the first call. Sign-in to the ad platform happens on the platform's own screen, so PaidSync never sees that password, and you can disconnect at any time. PaidSync is a third party that stores the platform's access tokens (encrypted, United States), so weigh that the way you would any hosted ads tool.

## Where the numbers come from

- Meta tools, 92 (53 read, 36 write, 3 for the connection): [paidsync.ai/meta-ads-mcp](https://paidsync.ai/meta-ads-mcp) and [paidsync.ai/capability-matrix.json](https://paidsync.ai/capability-matrix.json).
- 630+ tools across 14 platforms: tools that call an ad or analytics platform's API, from [paidsync.ai/capability-matrix.json](https://paidsync.ai/capability-matrix.json) (636 on 11 December 2026). The server's own catalog also holds account, helper and cross-platform tools, so `paidsync_context` lists more.

Checked on 11 December 2026. The catalog changes as tools ship. `paidsync_context` returns the live list, and it wins if this file disagrees.

More setup guides: [Claude Code](https://paidsync.ai/connect/google-ads-to-claude-code), [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/meta-ads-mcp](https://paidsync.ai/meta-ads-mcp).

## Get help

- Report a tool bug or ask for a tool: [open an issue](../../issues/new) (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). Never paste a token or customer data into an issue.
- Account questions: support@paidsync.ai
- Plans: [paidsync.ai/pricing](https://paidsync.ai/pricing)

This repository holds docs and client configs. The server itself is hosted by PaidSync, and its source is not published here.

## License

MIT for the contents of this repository. See [LICENSE](./LICENSE).
