# Installing the PaidSync Meta Ads MCP server

Instructions for an AI agent that is setting this server up for a user.

The Meta Ads address of PaidSync's hosted MCP server: 99 Meta tools (55 read, 40 change, 4 for the connection), plus 5 for lead forms and customer lists that only Claude clients get. A free plan, no card (https://paidsync.ai/pricing). For all 14 platforms on one connection, use `https://mcp.paidsync.ai/mcp` instead and follow https://github.com/PaidSync/paidsync-mcp/blob/main/llms-install.md. Add one of the two, not both.

## Server

- Transport: Streamable HTTP
- Address: `https://mcp.paidsync.ai/mcp/meta-ads`
- Auth: OAuth. The client signs the user in to PaidSync on first use. Do not put a key in the URL.

## Steps by client

- **Claude Code:** `claude mcp add --transport http paidsync-meta-ads https://mcp.paidsync.ai/mcp/meta-ads`, then `/mcp` in a session to sign in. Add `--scope user` for every project.
- **Cursor:** add `{"mcpServers": {"paidsync-meta-ads": {"url": "https://mcp.paidsync.ai/mcp/meta-ads"}}}` to `.cursor/mcp.json` or `~/.cursor/mcp.json`, then the user signs in from Customize (Settings, then MCP, in older versions).
- **Codex:** `codex mcp add paidsync-meta-ads --url https://mcp.paidsync.ai/mcp/meta-ads`, then `codex mcp login paidsync-meta-ads`.
- **Devin CLI and Devin Desktop:** `devin mcp add paidsync-meta-ads https://mcp.paidsync.ai/mcp/meta-ads`, then `devin mcp login paidsync-meta-ads`.
- **Windsurf versions that read `~/.codeium/windsurf/mcp_config.json`:** the Cursor entry with `serverUrl` instead of `url`.
- **Claude (claude.ai, Desktop):** the user adds a custom connector with the address above under Customize, then Connectors. An agent cannot do this step for them.
- **ChatGPT:** the user installs the PaidSync app from Plugins (https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc), which covers all 14 platforms, or, in ChatGPT on the web, adds this address as a custom MCP server with OAuth (https://developers.openai.com/api/docs/guides/custom-mcp-server).

## After connecting

1. Ask the user to say "Connect my Meta Ads" and open the link, which goes to the platform's own sign-in screen.
2. Verify with: "List my Meta ad accounts and show last 7 days spend by campaign."
3. The client's tool list is the full list for this address; docs/tools.md describes each tool. Tools for other platforms and the `paidsync_context` catalog are on the main address only.

## Rules for the agent

- Run any tool that offers `dry_run` as a preview first, show it to the user, and apply only after they confirm.
- Pass `confirm_destructive` only after the user approved that exact change.
- When the user has several accounts and has not named one, ask. Never guess.
