# Meta Ads prompts

Paste these into Claude, Claude Code, Cursor, Codex or any MCP client once the Meta Ads address of PaidSync is connected. In ChatGPT this address lists reports and four change tools, for creating a campaign, ad set, creative and ad.

## 1. Weekly read

```
Show me the last 7 days by campaign, then by placement.
```

Tools: `get_fb_performance`, `get_fb_performance_by_placement`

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

## 6. Budget pacing

```
My monthly Meta budget is $5,000. Am I on track, and where will the month end?
```

Tools: `get_fb_budget_pacing`

## 7. Lookalike, previewed

```
Build a lookalike audience from my purchasers list, as a preview.
```

Tools: `list_fb_audiences`, `create_fb_lookalike_audience`

## 8. Test a new audience

```
Copy my best ad set as paused, after showing me the preview. Then preview a new interest audience on the copy.
```

Tools: `duplicate_fb_adset`, `search_fb_interests`, `update_fb_adset`

## 9. Creative fatigue

```
Which of my ads does Meta flag for creative fatigue?
```

Tools: `get_fb_ad_performance`

## 10. Pick an account

```
List my Meta ad accounts and switch to the one for the EU store.
```

Tools: `list_fb_ad_accounts`, `set_fb_ad_account`

Every tool named here is described in [docs/tools.md](../docs/tools.md).
