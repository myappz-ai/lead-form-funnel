# Step 8: Create custom fields in the CRM and map the form

**Goal:** every form answer lands on the contact in its own field.

## 8a. Check what already exists
`query_custom_fields` (pass `sub_account_id` on agency connectors). Reuse fields that match; don't create duplicates.

## 8b. Create the missing fields
One **single line** field per form question, with short names:
| Form question | Field |
|---|---|
| How much work experience do you have? | Work experience |
| Are you comfortable making phone calls…? | Comfortable with daily calls |
| How soon can you join? | Joining time |
| How many years of academic experience…? | Academic experience |
| Which area do you live in? | Standard **City** field (no new field needed) |

If the CRM API has no "create field" tool (common), use the CRM settings screen: **Settings → Fields → Add Field → Single Line → Field label → Save**. The user signs in. You never type their password.

## 8c. Connect the Meta form to the CRM (`map_lead_form`)
1. Call it with the **form ID** and an explicit `fields` list (question → field). Don't rely on auto-mapping.
2. **Read the preview.** Fix anything wrong. Seen in a real run: "Are you comfortable making phone calls…" auto-mapped to **Phone**, which would overwrite the phone number.
3. Confirm. Expect "connected: new leads from this form are saved as contacts". Only new leads sync; earlier ones don't.

## Verify
Read the mapping back: every question goes to the right field, and name and phone go to Full name and Phone.
