# Step 9: Create the CRM pipeline

**Goal:** a pipeline whose stages match how the team actually follows up.

## Ask
"What happens after someone applies or enquires?" Offer the template for their use case (`templates/pipeline-stages.md`) and let them edit it.

| Use case | Stages |
|---|---|
| Hiring | New Lead → Phone Call → Follow-up → Office Visit → Visit Follow-up → Lost |
| Enquiries / admissions | New Lead → Phone Call → Follow-up → Visit Booked → Visited → Won → Lost |
| Franchise / B2B | New Lead → Phone Call → Qualified → Meeting → Proposal → Won → Lost |

Stage names must be unique (use "Visit Follow-up", not a second "Follow-up").

## Tool
`create_pipeline` with `name` and `stages` (and `sub_account_id` on agency connectors) → preview → confirm.

## Verify
`get_pipeline_overview`: the new pipeline appears **in the right sub-account**, with the stages in order. If an earlier, unused pipeline was replaced, ask before deleting it.
