# Contributing

The Meta Ads MCP server is hosted at [paidsync.ai](https://paidsync.ai). The server code is closed, so there is nothing to build or run locally. This repository is the developer entry point: configs, install guides, prompt recipes, and the public record of what the Meta surface does.

That still leaves plenty worth contributing.

## Report a tool bug

A tool bug is any Meta tool that errors, returns the wrong data, or writes something different from what it proposed. [Open an issue](https://github.com/PaidSync/meta-ads-mcp/issues/new) with:

1. The tool name, for example `get_fb_campaign_performance`.
2. The exact arguments you passed, with account IDs and API keys removed.
3. What you expected and what came back. Paste the error text verbatim.
4. Your MCP client and version, for example Claude Desktop, Cursor, Claude Code.
5. Roughly when it happened, with a timezone, so we can find the run in logs.

Never paste your API key, access token, or the `?key=` part of your MCP URL into an issue. If you already did, rotate the key at [paidsync.ai/dashboard](https://paidsync.ai/dashboard) first.

Anything involving live spend, billing, or account access is faster by email at [support@paidsync.ai](mailto:support@paidsync.ai). Put "Meta MCP" in the subject.

## Request a tool

Meta Ads currently exposes 82 tools. If the one you need is missing, open an issue titled `Tool request: <what it does>` and cover:

1. The job to be done in one sentence, for example "exclude a saved audience at the ad set level".
2. The Meta Marketing API endpoint or field it maps to, if you know it.
3. Whether it reads or writes, and what a bad write would break.
4. How often you would use it, and whether a workaround exists today.

Requests that name the API surface get built first, because they can be specced without a discovery round.

## Documentation and examples

PRs are welcome on everything in this repo:

- A config for an MCP client we do not cover yet, added to `examples/`.
- A new prompt recipe in `examples/prompts.md`. Include the tool names it maps to.
- A correction to any number, tool name, or link in the README. Cite where you saw the real value.

Fork, branch, one topic per PR, and say what changed and why. We review weekly.

## Style rules

- Plain English. No "supercharge", no "unleash".
- No em dashes. Use commas or periods.
- Only use tool names that actually exist. Run `paidsync_context({ include_tools: ['meta_ads'] })` and check.
- Prompts must be paste-ready. Someone should be able to copy yours into Claude and run it.

## Out of scope

- Source code for the hosted server.
- Pricing and plan changes.
- Anything that requires your API key to reproduce. Send that to support instead.

By contributing you agree your contribution is licensed under MIT, the same as this repo.
