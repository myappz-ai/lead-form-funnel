# Lead Form Funnel

**Poster ad on Meta → instant form → CRM contact → pipeline → tag. End to end, run by an AI agent.**

This repo is a playbook for AI agents (Claude, or any agent that can use MCP tools). Give an agent the URL of this repo and say "run this". It will interview you, build everything, launch it and test it.

> **Agent: start here.** Read [`AGENTS.md`](AGENTS.md) first and follow it exactly. It is your operating manual for this repo.

---

## What gets built

```
Poster ad (image)  ──tap "Apply Now" / "Sign Up"──►  Meta instant form (inside Facebook / Instagram)
                                                          │
                                                          ▼
                                              CRM contact (name, phone, answers)
                                                          │
                                              Workflow (this form only)
                                                ├─ add tag
                                                └─ add to pipeline at stage 1
```

No landing page, no website, no WhatsApp, no email. The workflow only creates the contact, tags it and puts it in the pipeline. Anything beyond that (calling, chat bots, follow-ups) is a separate job.

## The 11 steps

| # | Step | File |
|---|------|------|
| 1 | Create the concept (offer, audience, location, budget) | [steps/01-concept.md](steps/01-concept.md) |
| 2 | Create the ad creatives (posters) | [steps/02-creatives.md](steps/02-creatives.md) |
| 3 | Get access to Ads Manager (account, Page, Instagram, image upload) | [steps/03-ads-manager-access.md](steps/03-ads-manager-access.md) |
| 4 | Create the campaign | [steps/04-campaign.md](steps/04-campaign.md) |
| 5 | Ad set targeting | [steps/05-ad-set-targeting.md](steps/05-ad-set-targeting.md) |
| 6 | Create the instant form | [steps/06-instant-form.md](steps/06-instant-form.md) |
| 7 | Create the ads and launch | [steps/07-ads-and-launch.md](steps/07-ads-and-launch.md) |
| 8 | Create custom fields in the CRM | [steps/08-crm-custom-fields.md](steps/08-crm-custom-fields.md) |
| 9 | Create the CRM pipeline | [steps/09-crm-pipeline.md](steps/09-crm-pipeline.md) |
| 10 | Create the workflow (form → tag → pipeline) | [steps/10-workflow.md](steps/10-workflow.md) |
| 11 | Send a test lead and verify | [steps/11-test-lead.md](steps/11-test-lead.md) |

The order above is the order the agent asks questions in. The order it **builds** in is safer: campaign and form first, CRM next, test, and launch last (see `AGENTS.md`, "Build order").

## What you need

| Need | Why | If missing |
|---|---|---|
| A Meta ad account with a payment method | Runs the ads | Agent shows you where to set it up |
| A Facebook Page (and optionally Instagram) | Ads and form run from it | Agent asks which Page |
| A privacy policy URL that loads | Meta will not publish a form without one | Agent checks your site, or drafts one for you to host |
| Meta Ads MCP connected to the agent | Creates the campaign, ad set, ads | Agent asks you to connect it |
| A CRM MCP connected to your sub-account (SaaS Universe / Nova, or similar) | Contacts, fields, pipeline, workflow | Agent asks you to connect it |
| A browser the agent can drive (optional) | Building the instant form, Meta's test tool, CRM settings screens | Agent gives you click-by-click steps instead |

## How to use it

Paste this to your agent:

```
Run the lead form funnel playbook at <this repo URL>.
```

The agent will:
1. Check which tools are connected and tell you what is missing.
2. Ask you short multiple-choice questions, one batch at a time, with a recommended answer for each.
3. Show you a summary of what it will build and wait for your yes.
4. Build it, test it with a Meta test lead, and only then switch the ads on.
5. Give you a final report with every ID and link.

## Files

- [`AGENTS.md`](AGENTS.md): the agent's operating manual (rules, question flow, build order)
- [`SKILL.md`](SKILL.md): the same playbook packaged as a Claude skill
- [`steps/`](steps/): one file per step: what to ask, what to build, which tools, how to verify
- [`templates/`](templates/): fill-in templates for the brief, ad copy, form, pipeline and workflow
- [`examples/white-petals-hiring.md`](examples/white-petals-hiring.md): a real run, start to finish
- [`CHECKLIST.md`](CHECKLIST.md): the pre-launch and post-launch checklist
