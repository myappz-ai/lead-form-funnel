# Workflow spec

```yaml
name: "<Purpose> <Place> - Meta Lead"
trigger:
  type: meta_form_submitted
  meta_form: "<FORM_ID>"        # this form only, never "any form"
steps:
  - type: add_tag
    tags: ["<tag>"]
  - type: create_opportunity
    pipeline: "<Pipeline name>"
    stage: "<Stage 1>"
publish: true
```

Example call (SaaS Universe / Nova CRM, agency connector):
```json
{
  "name": "create_workflow",
  "arguments": {
    "sub_account_id": "<SUB_ACCOUNT_ID>",
    "name": "Hiring Coordinators Hennur - Meta Lead",
    "trigger": "meta_form_submitted",
    "trigger_meta_form": "<FORM_ID>",
    "steps": [
      {"type": "add_tag", "tags": ["hiring coordinator dec26"]},
      {"type": "create_opportunity", "pipeline": "Hiring - Hennur Coordinators", "stage": "New Lead"}
    ],
    "publish": true
  }
}
```
The first call returns a preview and a `preview_token`. Send the same arguments back with `confirm: true` and the token.
