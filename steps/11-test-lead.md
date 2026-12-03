# Step 11: Send a test lead and verify

**Goal:** prove the whole chain works before (or right after) the ads go live.

## Send the test lead
1. Open **https://developers.facebook.com/tools/lead-ads-testing** in the browser (the user must be signed in to Facebook as a Page admin).
2. **Page:** search and pick the brand Page.
3. **Form:** pick this campaign's form.
4. Click **Create lead**. You should see "Your test lead has been sent."
5. Only one test lead per form: click **Delete lead** before sending another.

## Verify in the CRM (wait about 10–30 seconds)
| Check | How |
|---|---|
| Workflow ran | `list_workflow_runs` for this workflow: 1 run, `completed`, no error |
| Contact created | `get_contact_360` (contact ID from the run): source "Meta paid" |
| Tag | The contact's tags include `<tag>` |
| Pipeline | The contact has an open opportunity in `<pipeline>` at `<stage 1>` |
| Answers | `query_custom_fields` with `contact_id`: every mapped field is **filled** |
| No overlap | Other "any Meta form" workflows show **no new run** at the test time |

Meta test leads carry dummy text (`<test lead: dummy data for …>`), and the phone may arrive empty. That's expected; check that fields are filled, not what they contain.

## Report as a table
Check / result / note. Then ask whether to delete the test contact in the CRM and the test lead in Meta.
