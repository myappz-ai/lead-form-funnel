# Step 5: Ad set targeting

**Goal:** show the ads only to people near the location, and send them to an instant form.

## Settings
| Field | Value |
|---|---|
| Optimisation goal | `LEAD_GENERATION` |
| Destination | `ON_AD` (instant form) |
| Promoted object | `{ "page_id": "<Page ID>" }` |
| Billing | Impressions |
| Location | `custom_locations`: latitude, longitude, radius in km (e.g. 5). `location_types`: home and recent. |
| Age | 18–65 (hiring) or as agreed |
| Audience | Advantage+ audience on (broad); no interest stacking unless the user asks |
| Placements | Advantage+ placements (automatic) |
| Status | Paused or draft |

## Finding coordinates
Geocode the business address (map search), confirm with the user ("5 km around Hennur, Bengaluru: 13.039, 77.641. Correct?").

## Tool
`ads_create_ad_set` → record the **ad set ID**.

## Verify
Read it back: radius, coordinates, age, destination ON_AD, no errors.
