# Step 4: Create the campaign

**Goal:** one Leads campaign, created paused or as a draft.

## Settings
| Field | Value |
|---|---|
| Objective | `OUTCOME_LEADS` |
| Name | `<Brand> \| <Purpose> \| <Audience> \| <Place radius> \| <Mon YYYY>` |
| Budget | Campaign budget (CBO), daily, in the smallest currency unit (₹500 = 50000) |
| Bid strategy | Lowest cost (no cap) |
| Special ad category | **Employment** if hiring and the ad runs in a region that requires it (e.g. US/EU/Canada). For India, Meta does not currently require it. Check with `ads_get_field_context` if unsure. Housing and credit offers have their own categories. |
| Status | Paused or draft |

## Tool
`ads_create_campaign` → record the **campaign ID**.

## Verify
`ads_get_ad_entities` (or `object_state=draft`): the objective, budget and name are right, with no active errors.
