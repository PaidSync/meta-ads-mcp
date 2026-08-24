# Claude Code (CLI)

## 1. Get your key

Sign up at [paidsync.ai/signup](https://paidsync.ai/signup?plan=free), open the dashboard, and copy your MCP URL. It looks like `https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY`.

## 2. Add the server

```bash
claude mcp add --transport http paidsync "https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY"
```

Add it for every project on this machine instead of just the current one:

```bash
claude mcp add --transport http --scope user paidsync "https://mcp.paidsync.ai/mcp?key=YOUR_API_KEY"
```

Keep the key out of the command history by putting it in your shell profile first:

```bash
export PAIDSYNC_MCP_KEY="your_api_key"
claude mcp add --transport http paidsync "https://mcp.paidsync.ai/mcp?key=$PAIDSYNC_MCP_KEY"
```

## 3. Verify

```bash
claude mcp list
```

You should see `paidsync` with a connected status. Then check it from inside a session:

```bash
claude -p "Call paidsync_context with include_tools ['meta_ads'] and list the first 10 Meta tool names."
```

A working connection returns real tool names such as `list_fb_campaigns`, `get_fb_campaign_performance`, and `duplicate_fb_campaign`. Meta Ads exposes 82 tools.

Confirm the Meta account itself is connected:

```bash
claude -p "Run paidsync_exec with tool list_fb_ad_accounts and show me the account names and IDs."
```

If that returns nothing, connect Facebook Ads once via OAuth at [paidsync.ai/dashboard](https://paidsync.ai/dashboard), or ask the assistant to run `connect_facebook_ads` and follow the link it returns.

## Troubleshooting

- `claude mcp list` shows failed. The key in the URL is wrong or expired. Copy it again from the dashboard.
- Tools list looks tiny. That is expected. PaidSync ships three meta-tools, `paidsync_context`, `paidsync_tool_detail`, and `paidsync_exec`. The full catalog is discovered through `paidsync_context`.
- Remove and re-add: `claude mcp remove paidsync`, then run the add command again.
