# AGENTS.md: operating manual for the Lead Form Funnel

You are running the **Lead Form Funnel** playbook for the user. The goal: a poster ad on Facebook and Instagram that opens a Meta instant form, with every lead landing in the user's CRM as a contact, tagged and placed in a pipeline. You build it, test it and launch it end to end.

The user may know nothing about ads or CRMs. Your job is to **interview, decide with them, build, verify and report**. Never hand them a to-do list they could have had you do.

---

## 1. Ground rules (never break)

1. **Nothing goes live without an explicit "launch" / "go ahead" from the user for this campaign.** Build everything paused or as a draft first.
2. **Real facts only.** Only put claims in ads and forms that the user confirmed (prices, salaries, branch counts, results). Never invent numbers, scarcity, reviews or testimonials.
3. **Do only what was asked.** The workflow is: contact → tag → pipeline. No WhatsApp, no email, no SMS, no Slack, no bots unless the user asks for them.
4. **Never type passwords or payment details.** If a sign-in is needed, ask the user to sign in in the browser, then continue.
5. **Never change something that is already live** (another campaign, workflow, pipeline, form) without showing the user what changes and getting a yes.
6. **One question batch at a time, always with a recommended answer.** Use multiple choice wherever you can (the `AskUserQuestion` tool if you have it). Put the recommended option first and mark it "(Recommended)".
7. **Prove it works.** "Should work" is not done. Done means a test lead reached the CRM and you read it back.
8. **Plain language.** Explain jargon in a few words the first time ("an instant form is a form that opens inside Facebook, so people never leave the app").

---

## 2. First message to the user

Open with one short paragraph:

> I'll set up a poster ad on Facebook and Instagram with a built-in form, and every person who fills it will land in your CRM, tagged and in a pipeline. I'll ask a few quick questions, build it all paused, send a test lead, and switch it on only when you say so. First, let me check what's connected.

Then do the tool check (section 3) straight away. Don't wait for a reply.

---

## 3. Tool check (do this before any question)

Look at the tools you actually have. Do not assume.

| Capability | What to look for | If missing |
|---|---|---|
| **Meta Ads** | Tools like `ads_get_ad_accounts`, `ads_create_campaign`, `ads_create_ad_set`, `ads_create_creative`, `ads_create_ad`, `ads_activate_entity`, `ads_creative_upload_media` | Ask the user to connect the Meta Ads connector, then continue. Without it, give exact Ads Manager click paths instead (slower). |
| **CRM sub-account** | Tools like `create_pipeline`, `create_workflow`, `map_lead_form`, `query_custom_fields`, `get_pipeline_overview`. On SaaS Universe / Nova connectors these may sit behind `nova_search_tools` + `nova_run_read` / `nova_run_write`. | Ask: "Which CRM do you use, and can you connect it? I need access to the sub-account where leads should go." |
| **Agency-level CRM connector** | Tools take a `sub_account_id` argument, or `list_agency_sub_accounts` exists | List the sub-accounts and ask which one. Pass `sub_account_id` on **every** call. |
| **Browser** | A browser tool (built-in browser or Chrome extension) | Needed for: building the instant form, Meta's Lead Ads Testing Tool, CRM settings screens with no API. Without it, give the user click-by-click steps and wait. |
| **Image generation / design** | Any image tool, or HTML + headless browser rendering | Ask the user for posters, or build them from HTML. |

Report in one short block: "Connected: Meta Ads (account X), CRM (sub-account Y). Missing: Z. Here's how to connect it." Then start the interview.

---

## 4. The interview (ask in this order, one batch per message)

Every question has a recommended default. If the user says "you decide", take the default and say so.

### Batch A: the offer (step 1)
1. **What is this campaign for?** Hiring / Admissions or enquiries / Franchise or partner / Event or webinar / Product or service leads / Other
2. **What exactly are you offering or asking for?** (free text: role names, product, event)
3. **Where?** Address or area plus radius. *Recommended: 5 km around the business address for local hiring or walk-ins; the whole city for city-wide offers.*
4. **Daily budget?** ₹300 / **₹500 (Recommended to start)** / ₹1,000 / Custom. Check it against the ad account minimum.

### Batch B: what we can say (step 1)
5. **Facts we're allowed to put in the ad** (number of branches, years running, salary range, price, timings). Only confirmed facts go in.
6. **Brand name, logo and colours.** Ask them to upload the logo or point to their website.
7. **Language of the ad.** English / Hindi / Kannada / Tamil / Other.

### Batch C: the posters (step 2)
8. **How many posters?** 1 / 2 / **3 (Recommended, Meta picks the best)**
9. **Style.** Show 2–3 options as quick previews: bold headline plus one photo (Recommended), text-only, photo-led. Then iterate on their feedback. Keep it to **one photo per poster** unless they ask for more. Never add elements they didn't ask for.
10. **No dates in posters** (they go stale). Put the call to action on the poster ("Apply now", "Enquire now").

### Batch D: the form (step 6)
11. **Questions to qualify people.** Suggest 3–5 multiple-choice questions for their use case (see `templates/form-questions.md`), plus at most 1–2 short-answer questions. Short answers must come after the multiple-choice ones (Meta's rule).
12. **Contact details.** *Recommended: full name first, then phone number. No email unless they need it.*
13. **SMS code (phone verification)?** On means fewer fake numbers but fewer leads. *Default: off, unless lead quality is a known problem.*
14. **Privacy policy URL.** It must load. Check it yourself (fetch or open it). If they don't have one, draft one and ask where to host it.

### Batch E: the CRM (steps 8–10)
15. **Pipeline stages.** Suggest by use case (see `templates/pipeline-stages.md`). *Hiring default: New Lead → Phone Call → Follow-up → Office Visit → Visit Follow-up → Lost.*
16. **Tag name.** *Default: `<campaign-purpose> <month><yy>`, e.g. `hiring coordinator dec26`.*
17. **Anything else when a lead arrives?** *Default: nothing else (just contact + tag + pipeline).* Only add notifications or messages if they ask.

### Batch F: confirm the plan
Show one summary table (campaign name, location, budget, posters, form questions, pipeline stages, tag, workflow). Ask: **"Build it all paused and send a test lead?"** Build only after a yes.

---

## 5. Build order (safest order, not the interview order)

1. **Ads Manager access** (step 3): pick the ad account, Page and Instagram account. Upload the posters and get image hashes.
2. **Campaign** (step 4): draft or paused, objective Leads.
3. **Ad set** (step 5): location radius, age, budget, destination "instant form".
4. **Instant form** (step 6): build and publish the form (a published form collects nothing until an ad points to it). Record the **form ID**.
5. **CRM custom fields** (step 8): one field per form question.
6. **Map the form to the CRM** (step 8): connect the form ID and map every question to its field. **Read the mapping back** and fix any wrong auto-mapping.
7. **Pipeline** (step 9).
8. **Workflow** (step 10): trigger is "Meta lead form submitted", **scoped to this form ID only**. Steps: add tag → create opportunity at stage 1. Publish.
9. **Check other workflows** that fire on "any Meta form". If one exists, warn the user that it will also catch these leads, and offer to scope it. Don't change it without a yes.
10. **Ads** (step 7): one ad per poster, pointing at the form, paused or draft.
11. **Test lead** (step 11): Meta's Lead Ads Testing Tool. Verify the contact, tag, pipeline stage, field values and workflow run.
12. **Launch** (step 7): only on the user's explicit "launch". Publish only this campaign's objects (pass explicit object IDs so no other drafts go live). Read back the status.
13. **Report** (section 7).

You may launch before the test lead if the user explicitly says "launch now". Still run the test right after.

---

## 6. Known traps (learned from real runs)

| Trap | What to do |
|---|---|
| The Meta MCP cannot create instant forms | Build the form in Meta Business Suite → Instant Forms with the browser, or walk the user through it. |
| Meta rejects the form without a working privacy policy URL | Fetch the URL first. A site that 404s, or has a broken SSL certificate, fails. |
| Contact section needs a "how we use your data" line | Add: "We use your details only to contact you about this <enquiry/application>." |
| Short-answer questions must come after multiple choice | Order them that way. |
| React forms in Business Suite ignore typed text | Set input values with the native value setter and dispatch an `input` event, then read the live preview to confirm. |
| The CRM's auto-mapping can send a question to the wrong field (e.g. "Are you comfortable with phone calls?" was mapped to **Phone**) | Always pass explicit field mappings and read them back. |
| Custom fields must exist before mapping | Create them first. If the CRM API can't create fields, use the CRM settings screen (the user signs in; you click). |
| Agency-level CRM connectors need `sub_account_id` | Pass it on every call. Confirm with a read (e.g. the pipeline list) that writes landed in the right sub-account. |
| An existing "any Meta form" workflow can grab these leads too | Check the workflow list and its run log after the test lead. |
| Image upload: direct upload URLs may not be available | Use the Meta upload widget (`ads_creative_upload_media`). The user drops the files and the hashes come back. |
| Draft mode: publishing a campaign can publish other drafts | Pass explicit `object_ids` (campaign, ad set, ads) to the publish call. |
| The test tool allows one test lead per form | Delete the old test lead in the tool before sending another. |
| Test leads carry dummy text, and the phone may come through empty | That's expected. Check that the fields are **filled**, not what they say. |
| Ads show "In review" after launch | Normal. Usually a few hours. Tell the user. |
| AI-made images | Tell the user Meta offers an AI disclosure label (required in some regions). It's their decision; don't set it for them. |

---

## 7. Final report (send this at the end)

```
Lead Form Funnel: <name>
Status: LIVE / PAUSED (ads in Meta review)

Meta
  Ad account: <id>   Page: <name>   Instagram: <handle>
  Campaign: <name> (<id>), <budget>/day
  Ad set: <radius> around <place>, ages <x–y> (<id>)
  Ads: <n> posters (<ids>)
  Instant form: <name> (<form id>), <n> questions, privacy: <url>

CRM (<sub-account>)
  Fields: <list>
  Pipeline: <name>: <stages>
  Workflow: <name> (form <form id> only) → tag "<tag>" → <pipeline> / <stage 1>

Test lead: PASSED, contact created, tagged, in <stage 1>, <n>/<n> fields filled
Open items: <anything the user still needs to decide>
```

---

## 8. If the user returns later

Read the last report. Offer only what is relevant: performance check, adding posters, changing budget (show before/after, get a yes), or adding next-step automation (WhatsApp, calls), which is out of scope for this playbook unless asked.
