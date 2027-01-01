# Meta Ads tools

Address: `https://mcp.paidsync.ai/mcp/meta-ads`

99 tools: 55 read, 40 change something in Meta Ads, 4 handle the connection to PaidSync. 38 of the 40 change tools show a preview first.

Counted on 1 January 2027 from the server version that was live that day. ChatGPT gets a shorter list (57 tools). The list your client shows is the live one and wins if this page disagrees.

Kind: `read` changes nothing. `change` writes to the platform. `connection` signs in, picks the account or reports a problem to PaidSync. Preview first: `yes` means the tool shows what it would do and sends nothing until it is called again to apply.

## Connection and accounts

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `connect_platform` | connection |  | Returns a sign-in link to connect Meta Ads to PaidSync. |
| `facebook_auth_status` | read |  | Shows whether Meta is connected, with which login, and when the sign-in expires. |
| `set_fb_ad_account` | connection |  | Chooses the ad account later calls work on. |
| `disconnect_facebook_ads` | connection | only if asked | Disconnects Meta from PaidSync and deletes the stored tokens; needs an explicit confirmation, and shows a preview only if you ask for one. |
| `list_fb_ad_accounts` | read |  | Lists the ad accounts your connected logins can open. |
| `get_fb_account_info` | read |  | Shows the account's currency, time zone, status, spending limit and balance. |
| `paidsync_report_issue` | connection |  | Sends PaidSync a short description of a problem; changes nothing in Meta. |

## Reports

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `get_fb_performance` | read |  | Campaign results: spend, impressions, clicks, CTR, CPC, conversions and ROAS. |
| `get_fb_adset_performance` | read |  | Results per ad set. |
| `get_fb_ad_performance` | read |  | Results per ad, with Meta's creative fatigue flag and ad rankings. |
| `get_fb_performance_by_placement` | read |  | Results by placement, such as Feed, Reels and Stories. |
| `get_fb_performance_by_device` | read |  | Results by device. |
| `get_fb_performance_by_age_gender` | read |  | Results by age and gender. |
| `get_fb_performance_by_country` | read |  | Results by country. |
| `get_fb_performance_by_time` | read |  | Results per day or month. |
| `get_performance_trend` | read |  | Daily spend, clicks and conversions with the direction of each. |
| `get_fb_attribution_breakdown` | read |  | Conversions by attribution window: 1-day click, 7-day click and 1-day view. |
| `get_fb_budget_pacing` | read |  | This month's spend against a monthly budget you give, with a month-end projection. |
| `get_fb_spend_limits` | read |  | Spend against each campaign's budget, spending limit and daily guard. |
| `get_fb_billing_transactions` | read |  | Shows amount spent, balance and spending cap. |
| `get_fb_graph_data` | read |  | Reads Meta fields the other tools do not cover, for objects in the chosen account. |

## Diagnosis and history

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `get_delivery_issues` | read |  | Lists ads and ad sets with delivery or publishing problems. |
| `validate_fb_ad_assets` | read |  | Checks image, Page access, Instagram account and placement before an ad is made; creates nothing. |
| `validate_fb_eu_targeting` | read |  | Checks whether the beneficiary and payer that Meta needs for EU ads are set. |
| `get_fb_account_activity` | read |  | Who changed what and when in the ad account. |

## Campaigns

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_campaigns` | read |  | Lists campaigns with status, objective and budget. |
| `create_fb_campaign` | change | yes | Creates a campaign, paused by default. |
| `update_fb_campaign` | change | yes | Changes a campaign's name, status, budget or bid strategy; the objective cannot be changed. |
| `pause_fb_campaign` | change | yes | Pauses a campaign. |
| `enable_fb_campaign` | change | yes | Turns a paused campaign on. |
| `duplicate_fb_campaign` | change | yes | Copies a campaign, with or without its ad sets and ads. |
| `delete_fb_campaign` | change | yes | Deletes a campaign for good, with its ad sets and ads. |
| `get_fb_copy_status` | read |  | Shows the progress of a large copy that Meta makes in the background. |

## Ad sets

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_adsets` | read |  | Lists ad sets, for one campaign or the account. |
| `get_fb_adset` | read |  | Reads one ad set: budget, schedule, placements, goal and learning phase. |
| `create_fb_adset` | change | yes | Creates an ad set with targeting, goal and budget, paused by default. |
| `update_fb_adset` | change | yes | Changes an ad set's budget, status, targeting, bidding or placements. |
| `pause_fb_adset` | change | yes | Pauses an ad set. |
| `enable_fb_adset` | change | yes | Turns a paused ad set on. |
| `duplicate_fb_adset` | change | yes | Copies an ad set, paused by default, with or without its ads. |
| `delete_fb_adset` | change | yes | Deletes an ad set. |
| `set_fb_adset_schedule` | change | yes | Sets the hours and days an ad set runs; needs a lifetime budget. |
| `plan_fb_adset_attribution_move` | read |  | Shows what moving ad sets to another attribution setting would create; changes nothing. |
| `move_fb_adset_attribution` | change | yes | Creates paused replacement ad sets with another attribution setting. |
| `cutover_fb_adset_attribution_move` | change | yes | Switches from the original ad sets to their replacements. |

## Ads and creatives

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_ads` | read |  | Lists ads with their copy. |
| `create_fb_ad` | change | yes | Creates an image, video or carousel ad, paused by default. |
| `create_fb_ad_from_post` | change | yes | Creates an ad from an existing Facebook or Instagram post. |
| `create_fb_dco_ad` | change | yes | Creates an ad set and ad that test combinations of images, titles and texts. |
| `update_fb_ad` | change | yes | Changes an ad's name, status or creative. |
| `pause_fb_ad` | change | yes | Pauses an ad. |
| `enable_fb_ad` | change | yes | Turns a paused ad on. |
| `duplicate_fb_ad` | change | yes | Copies an ad, paused by default. |
| `delete_fb_ad` | change | yes | Deletes an ad. |
| `list_fb_creatives` | read |  | Lists creatives with image, title and text. |
| `create_fb_creative` | change | yes | Creates a creative to use in an ad later. |
| `get_fb_ad_preview` | read |  | Returns Meta's preview link for a live ad; it works for about an hour. |
| `get_ad_preview` | read |  | Returns Meta's preview code for an ad or a creative. |
| `search_ad_library` | read |  | Searches Meta's Ad Library; Meta refuses most logins, and the reply then links the public page. |

## Images and videos

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_ad_images` | read |  | Searches the account's image library by name. |
| `list_fb_ad_videos` | read |  | Searches the account's video library by title. |
| `upload_fb_ad_image` | change | no | Uploads an image to the account from a link. |
| `upload_fb_ad_video` | change | no | Uploads a video to the account from a link. |
| `get_fb_video_upload_status` | read |  | Shows how far a video upload is. |
| `get_fb_ad_image_permalink` | read |  | Returns the full-size link of an ad image. |
| `get_fb_creative_hd_thumbnail` | read |  | Returns a large thumbnail for a video ad. |

## Targeting

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `search_fb_interests` | read |  | Finds interests and their ids. |
| `search_fb_behaviors` | read |  | Finds behaviours and their ids. |
| `search_fb_demographics` | read |  | Finds demographic segments and their ids. |
| `search_fb_locations` | read |  | Finds countries, regions, cities and zip codes with their keys. |
| `get_fb_locale_codes` | read |  | Finds Meta's codes for languages. |
| `get_fb_audience_insights` | read |  | Estimates the monthly audience size for a set of targeting choices. |
| `get_fb_account_controls` | read |  | Shows account-wide limits on age, locations, interests and placements. |
| `update_fb_account_controls` | change | yes | Changes the account-wide audience limits; they apply to every campaign. |

## Audiences

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_audiences` | read |  | Lists custom audiences, up to 5,000. |
| `create_fb_custom_audience` | change | yes | Creates a custom audience, for example from a customer list or website visitors. |
| `create_fb_engagement_audience` | change | yes | Creates an audience of people who engaged with a Page, Instagram account, form or video. |
| `create_fb_lookalike_audience` | change | yes | Creates one or more lookalike audiences from an existing audience. |
| `update_fb_audience` | change | yes | Renames an audience or changes its description. |
| `delete_fb_audience` | change | yes | Deletes an audience for good. |

## Lead forms

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `create_fb_lead_form` | change | yes | Creates a lead form on a Page. |

## Pixels, conversions and catalogs

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_pixels` | read |  | Lists the pixels on the ad account. |
| `get_fb_pixel_events` | read |  | Shows which events a pixel received, per day and hour. |
| `get_fb_pixel_health` | read |  | Shows when the pixel last fired, match quality and Conversions API overlap. |
| `configure_fb_pixel` | change | yes | Changes a pixel's name, automatic matching or first-party cookie setting. |
| `list_fb_custom_conversions` | read |  | Lists custom conversions, or checks why one is not counting. |
| `create_fb_custom_conversion` | change | yes | Creates a custom conversion from a pixel or CRM event. |
| `list_fb_catalogs` | read |  | Lists product catalogs of your connected businesses. |
| `get_fb_catalog` | read |  | Shows one catalog's product count, event sources and product sets. |

## Budget schedules and rules

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_budget_schedules` | read |  | Lists planned temporary budget increases. |
| `create_fb_budget_schedule` | change | yes | Plans a temporary budget increase; Meta offers no way to edit or cancel it through an app. |
| `list_fb_automated_rules` | read |  | Lists automated rules. |
| `create_fb_automated_rule` | change | yes | Creates a rule that pauses, changes budgets or alerts; it runs by itself once made. |
| `set_fb_daily_spend_guard` | change | yes | Sets a daily spend limit that Meta's own rules check every 30 minutes. |

## Pages and people

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_fb_pages` | read |  | Lists the Facebook Pages your login manages. |
| `list_fb_instagram_accounts` | read |  | Lists the Instagram accounts linked to your Pages. |
| `list_fb_account_access` | read |  | Shows who has access to the ad account and its Business. |
| `invite_fb_business_user` | change | yes | Invites a person to the Business by email. |
| `remove_fb_account_access` | change | yes | Removes a person, partner or open invitation. |

## Only in Claude

These handle personal contact data or return a key, so PaidSync lists them only to Claude clients. They are not in the count above.

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `upload_customer_list_to_fb_audience` | change | yes | Adds customer contacts to an audience; they are hashed before they are sent to Meta. |
| `list_fb_lead_forms` | read |  | Lists a Page's lead forms with their lead counts. |
| `get_fb_leads` | read |  | Reads the leads of a form, where Meta has given the connection that permission. |
| `create_fb_test_lead` | change | yes | Sends one test lead through a form. |
| `delete_fb_test_lead` | change | yes | Deletes the test lead of a form; real leads are never touched. |
