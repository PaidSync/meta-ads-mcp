# Meta Ads example prompts

Paste any of these into Claude, ChatGPT, Gemini, Cursor, or Perplexity once PaidSync is connected. Every prompt below maps to real tools in the Meta surface, and the tool names are listed under each one so you can see what the assistant will call.

Start any session with `paidsync_context({ include_tools: ['meta_ads'] })` so the assistant loads the live Meta catalog first. Writes are approval-gated, so you will see a proposal in chat before anything changes.

## Setup and account selection

```
Connect my Facebook Ads account, list every ad account I can access, and set the
one named "Acme DTC" as active. Then show me which Facebook Pages and Instagram
accounts are linked to it.
```
Tools: `connect_facebook_ads`, `list_fb_ad_accounts`, `set_fb_ad_account`, `list_fb_pages`, `list_fb_instagram_accounts`

## Reporting

```
Pull Meta performance for the last 7 days. Spend, purchases, CPA, and ROAS at the
campaign level, sorted by spend. Flag anything spending over $500 with fewer than
5 purchases.
```
Tools: `get_fb_campaign_performance`, `get_fb_performance`

```
Break my last 30 days of Meta spend down by placement, then by device, then by
country, then by age and gender. Tell me which slice is quietly eating budget
with no purchases, and which age bracket I should exclude.
```
Tools: `get_fb_performance_by_placement`, `get_fb_performance_by_device`, `get_fb_performance_by_country`, `get_fb_performance_by_age_gender`

```
Show me Meta performance by hour of day and day of week for the last 30 days.
If evenings convert twice as well as mornings, propose a dayparting schedule.
```
Tools: `get_fb_performance_by_time`, `set_fb_adset_schedule`

```
Am I on pace to spend my Meta budget this month? Show budget pacing per campaign
and tell me which ad sets need a budget change to land on target.
```
Tools: `get_fb_budget_pacing`, `get_fb_adset_performance`

## Optimization and cleanup

```
List every active Meta campaign, pull ad-level performance for the last 14 days,
and pause any ad with more than 50 clicks and zero purchases. Show me the list
before you pause anything.
```
Tools: `list_fb_campaigns`, `get_fb_ad_performance`, `pause_fb_ad`

```
My best Meta campaign is "Q3 Prospecting". Duplicate it paused, raise the ad set
budget by 30% on the duplicate, and leave the original untouched.
```
Tools: `duplicate_fb_campaign`, `list_fb_adsets`, `update_fb_adset_budget`

```
Create an automated rule on my Meta account that pauses any ad set whose cost per
purchase goes above $75 over a 3 day window, and notifies me when it fires.
```
Tools: `create_fb_automated_rule`

## Building campaigns

```
Build a new Meta conversions campaign called "Winter Launch". One ad set targeting
US women 25 to 44 interested in skincare, $80 a day, optimizing for purchases.
Show me the structure before you create anything.
```
Tools: `create_fb_campaign`, `search_fb_interests`, `create_fb_adset`

```
Upload these three images and this video, build the creative with my primary text
and headline, then create the ads in the "Winter Launch" ad set. Validate the
assets before publishing.
```
Tools: `upload_fb_ad_image`, `upload_fb_ad_video`, `validate_fb_ad_assets`, `create_fb_creative`, `create_fb_ad`

```
Build a DCO ad in the "Winter Launch" ad set with 4 images, 3 headlines, and 2
primary texts so Meta can mix and match the combinations.
```
Tools: `create_fb_dco_ad`

## Audiences

```
Create a custom audience of everyone who purchased in the last 180 days, then a
1% lookalike of that audience for the United States, and tell me the estimated
reach of each.
```
Tools: `create_fb_custom_audience`, `create_fb_lookalike_audience`, `get_fb_audience_insights`

```
Build an engagement audience of everyone who watched 50% or more of my Instagram
video ads in the last 90 days, and show me interest targets close to "home fitness"
that I am not already using.
```
Tools: `create_fb_engagement_audience`, `search_fb_interests`

## Signals and billing

```
List my Meta pixels, show the events each one fired in the last 7 days, and tell
me which custom conversions have stopped receiving data.
```
Tools: `list_fb_pixels`, `get_fb_pixel_events`, `list_fb_custom_conversions`

```
Pull my Meta billing transactions for the last 3 months and reconcile the totals
against reported campaign spend for the same period.
```
Tools: `get_fb_billing_transactions`, `get_fb_performance`
