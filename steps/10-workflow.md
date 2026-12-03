# Step 10: Create the workflow

**Goal:** the moment someone submits **this** form, they're tagged and added to the pipeline. Nothing else.

## Workflow
| Part | Value |
|---|---|
| Name | `<Purpose> <Place> - Meta Lead` |
| Trigger | `meta_form_submitted` with `trigger_meta_form = <form ID>`. **This form only**, never "any form". |
| Step 1 | `add_tag`: `["<tag>"]` |
| Step 2 | `create_opportunity`: pipeline `<pipeline>`, stage `<stage 1>` |
| Publish | Yes |

No WhatsApp, email, SMS or notifications unless the user asks.

## Tool
`create_workflow` (or `update_workflow_steps` to change one) → preview (shows the trigger and steps) → confirm.

## Verify
- Open the workflow in the CRM builder, or `get_workflow_details`: the trigger shows **this form's name**, the steps are tag → opportunity, and the opportunity step shows the right pipeline and stage.
- The builder's trigger panel should say "N of N mapped" for form fields.

## Check for overlap
`list_workflows`: is any other published workflow triggered by "Meta Lead Form" with no form filter? If so, it may also catch these leads. Tell the user, offer to scope it to its own forms, and don't change it without a yes. The test lead in step 11 shows whether it fired.
