# Meta Ads MCP troubleshooting

## A Facebook or Instagram ad account is missing

It was not selected on Facebook's permission screen. Ask "Connect my Meta Ads" once more and leave every business and ad account ticked that you want to use. Then check with "List my Meta ad accounts".

## I get reports, but changes fail

Facebook knows you as somebody who may only view. In Meta Business Settings, your role on the ad account has to allow managing campaigns. In ChatGPT the reason can be another one: there, this address has four change tools, and they only create a campaign, an ad set, a creative or an ad.

## The budget or status is still the old one

Look at the last answer. 38 of the 40 change tools first return a preview and wait. Tell the assistant to apply it. For pausing, enabling and deleting it also has to send `confirm_destructive`, which it should do only after you agreed.

## My new campaign does not deliver

New campaigns, ad sets and ads are made paused unless you asked for them live, and each level has to be on. If all are on, ask "Are any of my ads or ad sets stuck in review or limited?" (`get_delivery_issues`).

## The lead tools are not there

Reading leads, lead form lists, test leads and customer list uploads are shown to Claude clients only. `get_fb_leads` also needs Meta's lead permission on your connection.

## The objective or the attribution setting cannot be edited

Meta fixes both when the campaign or ad set is made. The attribution tools build a paused replacement for you to review.

## I cannot cancel a temporary budget increase

Meta gives apps no way to edit or cancel one after it is made.

## The Ad Library search only returns a link

Meta refuses this search for most logins. `search_ad_library` then gives you the link to Meta's public Ad Library page.

## Zero tools, or a new sign-in every time

Finish the PaidSync sign-in in the app you use: `/mcp` in Claude Code, `codex mcp login paidsync-meta-ads` for Codex, Customize in Cursor, the connector page in Claude. Signed in to PaidSync with the wrong login? Sign out at [paidsync.ai](https://paidsync.ai) first. A firewall has to let HTTPS through to `mcp.paidsync.ai` and `api.paidsync.ai`.

## Something else

Write an issue with the tool name and the error text ([what helps](../CONTRIBUTING.md)), or mail support@paidsync.ai.
