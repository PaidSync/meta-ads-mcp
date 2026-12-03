# Meta Ads prompts

Paste these into Claude, ChatGPT, Cursor, Codex or any MCP client once PaidSync is connected.

Most prompts below that change something preview first and wait for your confirmation. Checks vary by tool: some configuration and upload tools apply on the first call, so read the tool's notes before you approve.

## 1. Weekly read

```
Show me the last 7 days by campaign, then by placement, and tell me which ad sets are pacing under budget.
```

Tools: `get_fb_performance`, `get_fb_performance_by_placement`, `get_fb_budget_pacing`

## 2. Pause the expensive ones, previewed

```
Which ads have a cost per purchase above $60 this week? Preview pausing their ad sets. Do not apply yet.
```

Tools: `get_fb_ad_performance`, `pause_fb_adset`

## 3. Audience breakdown

```
Break down last month's results by age and gender, then by country.
```

Tools: `get_fb_performance_by_age_gender`, `get_fb_performance_by_country`

## 4. Delivery issues

```
Are any of my ads or ad sets stuck in review or limited? Tell me why.
```

Tools: `get_delivery_issues`

## 5. Pixel check

```
Is my pixel firing purchase events? Show the last 7 days of pixel events.
```

Tools: `list_fb_pixels`, `get_fb_pixel_events`

## 6. Lookalike, previewed

```
Build a lookalike audience from my purchasers list, as a preview.
```

Tools: `create_fb_lookalike_audience`

## 7. Test a new audience

```
Duplicate my best ad set with a new interest audience, paused.
```

Tools: `duplicate_fb_adset`, `search_fb_interests`

## 8. Lead forms

```
Show the leads count and cost per lead for each lead form this month.
```

Tools: `list_fb_lead_forms`, `get_fb_adset_performance`

## 9. Pick an account

```
List my Meta ad accounts and switch to the one for the EU store.
```

Tools: `list_fb_ad_accounts`, `set_fb_ad_account`

## 10. Ad Library

```
What ads are competitors running in the Meta Ad Library for 'running shoes'?
```

Tools: `search_ad_library`

Tool names come from the PaidSync tool pages on paidsync.ai. `paidsync_context` returns the live catalog.
