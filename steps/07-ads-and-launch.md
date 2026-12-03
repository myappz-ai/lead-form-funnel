# Step 7: Create the ads and launch

**Goal:** one ad per poster, all opening the instant form; switched on only after the user says "launch".

## Create a creative per poster (`ads_create_creative`)
| Field | Value |
|---|---|
| page_id | Brand Page |
| instagram_user_id | Brand Instagram (needed for Instagram placements) |
| image_hash | From step 3 |
| lead_gen_form_id | From step 6 |
| call_to_action_type | `APPLY_NOW` (hiring) / `SIGN_UP` / `GET_QUOTE` / `LEARN_MORE` |
| message (primary text) | 3–5 short lines: who's offering, what, where, "Tap <button> and fill a 1-minute form." |
| headline | The offer in under 40 characters |
| self_ai_disclosure | Leave unset unless the user decides |

## Create the ads (`ads_create_ad`)
One per creative, under the ad set: `creative = {"creative_id": "<id>"}`. They're created paused, or staged as a draft.

## Launch (only after an explicit "launch")
1. Read the drafts: `ads_get_ad_entities` with `object_state=draft` and `object_ids=[campaign]`. Check `active_errors` is empty.
2. Publish **only this campaign's objects**: `ads_activate_entity` with `entity_id=<campaign>`, `object_ids=[campaign, ad set, ad1, ad2, ad3]` and `publish_as_active=true`. Don't publish other drafts in the account.
3. Read back the live ads: `status=ACTIVE`, `effective_status=IN_PROCESS` (in review) is normal. Review usually takes a few hours.

## Tell the user
"Live and in Meta review. Ads start showing once approved. Watch for 'In review' changing to 'Active' in Ads Manager."
