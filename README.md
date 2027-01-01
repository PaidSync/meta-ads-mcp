# Meta Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect Facebook and Instagram ads to Claude, ChatGPT, Cursor, Codex or any MCP client. The assistant reads your results and makes the changes you ask for.

- **Address:** `https://mcp.paidsync.ai/mcp/meta-ads`
- **Tools:** 99 Meta tools (55 read, 40 change, 4 for the connection), plus 5 for lead forms and customer lists that only Claude clients get. Each one is described in [docs/tools.md](./docs/tools.md).
- **Setup:** sign in with OAuth, no Meta developer app and nothing to host.
- **Plans:** a free plan, no card ([pricing](https://paidsync.ai/pricing)).

You get Facebook and Instagram ads here and nothing else, which keeps the tool list short. If the same chat should also see Google Ads, TikTok or GA4, add `https://mcp.paidsync.ai/mcp` instead: one connection, 14 platforms, 770+ tools ([how](https://github.com/PaidSync/paidsync-mcp)). Both take the same PaidSync login. PaidSync is a third party, independent of Meta.

## Prompts to try

1. "Show me the last 7 days by campaign, then by placement." (`get_fb_performance`, `get_fb_performance_by_placement`)
2. "Which ads have a cost per purchase above $60 this week? Preview pausing their ad sets. Do not apply yet." (`get_fb_ad_performance`, `pause_fb_adset`)
3. "Break down last month's results by age and gender, then by country." (`get_fb_performance_by_age_gender`, `get_fb_performance_by_country`)
4. "Are any of my ads or ad sets stuck in review or limited? Tell me why." (`get_delivery_issues`)
5. "Is my pixel firing purchase events? Show the last 7 days of pixel events." (`list_fb_pixels`, `get_fb_pixel_events`)

More in [examples/prompts.md](./examples/prompts.md).

## What it can do

- **Read.** Campaign, ad set and ad results, breakdowns by placement, device, country, age and gender and time, budget pacing, delivery issues, pixel events, custom conversions, catalogs and account activity.
- **Change.** Budgets, status, schedules and targeting on campaigns, ad sets and ads; audiences; pixel settings; account-wide audience limits; who has access to the ad account.
- **Create.** Campaigns, ad sets, ads, creatives (image, video and carousel), dynamic creative ads, custom, lookalike and engagement audiences, lead forms, custom conversions, automated rules and budget schedules.
- **Accounts.** `list_fb_ad_accounts` shows every ad account your login can open and `set_fb_ad_account` picks the one to work on.

## Limits

- Only the ad accounts you leave selected on Facebook's permission screen are visible. Connect again to add one.
- Changes need a role on the ad account that allows managing campaigns; a view-only role gives reports only.
- Reading leads, listing lead forms, test leads and customer list uploads are listed only to Claude clients. Reading leads also needs Meta's lead permission on the connection.
- Uploading an image or video has no preview.
- A campaign's objective and an ad set's attribution setting cannot be changed after creation. The attribution tools build paused replacements instead.
- A temporary budget increase cannot be edited or cancelled through an app once it is made, because Meta offers no way to do it.
- Meta refuses Ad Library searches for most logins. `search_ad_library` then links Meta's public Ad Library page.
- Catalogs are read, not built.

## Checks before changes

These apply in any MCP client. You can still ask for a live change, and then it happens.

- **Preview first.** 38 of the 40 change tools return a preview by default (`dry_run`) and change nothing until a second, explicit call. The two uploads (`upload_fb_ad_image`, `upload_fb_ad_video`) have none.
- **Confirmation.** Pausing, enabling, deleting and disconnecting also refuse to run without `confirm_destructive`.
- **Safe starting state.** New campaigns, ad sets and ads start paused unless you ask for them live.
- **Approval in your app.** Most MCP clients can stop and ask before a tool runs. Keep it on, above all for uploads, which have no preview.
- **Where the login is kept.** Your Meta token sits encrypted in Google Cloud in the United States until you disconnect, when it is deleted.

## Set up

```
https://mcp.paidsync.ai/mcp/meta-ads
```

Nothing to install, no key. On the first call your client shows the PaidSync sign-in; a Google sign-in there opens an account for new users, and email sign-up is at [paidsync.ai/signup](https://paidsync.ai/signup).

**Claude (claude.ai and Claude Desktop).** Open Customize, then Connectors, click `+`, choose Add custom connector and paste the address. OAuth is the sign-in method; click Connect, then Approve. Claude clients also get the five lead form and customer list tools. Team and Enterprise need an Owner to add the connector once; free Claude accounts can hold a single custom connector ([details](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). [The directory listing](https://claude.ai/directory/connectors/paidsync-mcpp) connects the 14-platform address, and [Meta Ads Skills by PaidSync.ai](https://claude.com/marketplace/plugins/meta-ads-skills-by-paidsync-ai) adds ready-made Meta skills.

**ChatGPT.** In ChatGPT this address lists 57 tools, and only four of them change something in the account: creating a campaign, an ad set, a creative and an ad. The listed app has more change tools, so use it if you want to edit campaigns from ChatGPT. You find the [app](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc) under Plugins, published by Advanced Technology Labs LLC, which operates PaidSync. This address on its own goes in through Add custom MCP server on ChatGPT's website ([steps](https://developers.openai.com/api/docs/guides/custom-mcp-server)).

**Claude Code plugin.** `/plugin install paidsync-meta-ads --marketplace PaidSync/meta-ads-mcp`. The Meta Ads Skills plugin above brings its own connection, so choose one of the two.

**Claude Code.** One command, then `/mcp` in a session to sign in (add `--scope user` for all your projects):

```bash
claude mcp add --transport http paidsync-meta-ads https://mcp.paidsync.ai/mcp/meta-ads
```

**Cursor.** Put this in `.cursor/mcp.json` (one project) or `~/.cursor/mcp.json` (all projects), then sign in from Customize, or from Settings, MCP in older versions:

```json
{
  "mcpServers": {
    "paidsync-meta-ads": { "url": "https://mcp.paidsync.ai/mcp/meta-ads" }
  }
}
```

**Codex.** These lines go into `~/.codex/config.toml`, followed by `codex mcp login paidsync-meta-ads`. With `writes`, Codex asks you before a tool that changes something:

```toml
[mcp_servers.paidsync-meta-ads]
url = "https://mcp.paidsync.ai/mcp/meta-ads"
default_tools_approval_mode = "writes"
```

**Gemini CLI.** `gemini extensions install https://github.com/PaidSync/meta-ads-mcp` adds the address. Then run `/mcp auth paidsync-meta-ads`.

**Then connect the ad account.** Ask "Connect my Meta Ads" and follow the link to Facebook's own screen. Keep every business and ad account you need ticked there, because an account you leave out stays invisible. "List my Meta ad accounts" shows what came through.

Ready-made files, Devin and Windsurf included, are in [examples](./examples). An AI agent can follow [llms-install.md](./llms-install.md). If an ad account is missing or the client shows 0 tools, see [docs/troubleshooting.md](./docs/troubleshooting.md).

## Let your assistant read this repository

The program in [help-server](./help-server/server.mjs) gives an assistant this documentation as tools: find the right Meta tool for a question, see what it changes, check a limit, look up a fix. It runs on your own computer, never logs in to Facebook and has no access to ads, leads or pixels. Node.js 20 or newer is enough:

```bash
claude mcp add meta-ads-help -- node "$PWD/help-server/server.mjs"
```

Run it where you cloned the repository. A [Dockerfile](./Dockerfile) is included.

## How it compares with Meta's own server

[Meta's ads MCP overview](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview), read on 1 January 2027, says its server is hosted at `https://mcp.facebook.com/ads`, works with any MCP-compatible AI agent, pulls detailed reporting, creates and edits campaigns, ad sets and ads, and also covers catalog creation, A/B tests and conversion lift studies. If you only advertise on Meta, start there. PaidSync fits when Meta is one of several channels and you want Meta, Google Ads, LinkedIn, GA4 and the others in one PaidSync connection.

## Questions

### Which Meta Ads MCP server should I use?

[Meta's own hosted server](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview) is the natural start if Meta is your only channel, or if you need to create catalogs or lift studies. PaidSync is built for teams that run Meta next to other platforms.

### Do I need a Meta developer app or an access token?

No. You sign in on Facebook's own screen. There is no app to create and no token to paste.

## Sources and help

Tool counts: [docs/tools.md](./docs/tools.md), 1 January 2027; the live list in your client is the one that counts. Meta's facts: [Meta's overview page](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview), same date.

Setup guides: [Claude](https://paidsync.ai/connect/meta-ads-to-claude), [ChatGPT](https://paidsync.ai/connect/meta-ads-to-chatgpt), [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/meta-ads-mcp](https://paidsync.ai/meta-ads-mcp).

Found a wrong number or a broken tool? [Write an issue](../../issues/new) with the tool name and the error text, never a token or a customer's data ([what to include](./CONTRIBUTING.md)). For billing or access, mail support@paidsync.ai.

[MIT](./LICENSE) covers the files here. The server itself is PaidSync's hosted service, with closed source.
