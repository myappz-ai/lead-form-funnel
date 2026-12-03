# Worked example: White Petals Pre-School, coordinator hiring (Dec 2026)

A real run of this playbook, start to finish, in one evening.

## 1. Concept
- Hiring Academic Coordinator and Admin Academic Coordinator at the Hennur office, Bengaluru
- 5 km radius, ages 18–65, ₹500/day
- Confirmed fact used: "25+ branches across Karnataka"

## 2. Creatives
- 3 posters, 1080×1350, bold headline + one photo each, built in HTML and rendered with Playwright
- Feedback rounds: "too little text" (went back to the earlier, fuller design); "remove the second small photo" (one photo only); "14+ branches → 25+"

## 3. Ads Manager access
- Ad account (INR, minimum daily budget checked), the brand Page (lead ads terms accepted), the brand Instagram
- Upload URL tool unavailable, so the upload widget was used; the user dropped 3 PNGs and the hashes came back

## 4–5. Campaign and ad set
- `OUTCOME_LEADS`, campaign budget ₹500/day
- Ad set: `LEAD_GENERATION`, `ON_AD`, custom location 13.039, 77.641 radius 5 km, home + recent, 18–65, Advantage+ audience and placements

## 6. Instant form
- Built in Business Suite with the browser
- The user trimmed it to 5 questions: work experience; comfortable with daily calls and meetings; how soon can you join; years of academic experience; area in Bengaluru (short answer)
- Contact: Full name, then Phone. No email, no SMS code
- First privacy page attempt failed (a site page not yet published); the user gave an existing working URL
- Data line: "We use your details only to contact you about this job application."

## 7. Ads and launch
- 3 creatives with `lead_gen_form_id`, CTA `APPLY_NOW`; 3 ads in the ad set
- Published with explicit `object_ids` so 21 other unrelated drafts stayed untouched; ads read back ACTIVE / IN_PROCESS

## 8. CRM fields and mapping
- The CRM API couldn't create fields; the user signed in and the agent created 4 single-line fields in Settings → Fields
- Auto-mapping sent "comfortable making phone calls" to **Phone**. Caught in the preview and mapped explicitly; area mapped to City

## 9. Pipeline
- "Hiring - Hennur Coordinators": New Lead → Phone Call → Follow-up → Office Visit → Visit Follow-up → Lost

## 10. Workflow
- Trigger: this Meta form only. Steps: tag `hiring coordinator dec26` → opportunity in Hiring - Hennur Coordinators at New Lead. Published
- Checked in the CRM builder: trigger shows the form name, "7 of 7 mapped"

## 11. Test lead
- Meta Lead Ads Testing Tool → Page → form → Create lead
- Within 5 seconds: contact created (source Meta paid), tag added, in New Lead, 4 of 4 answer fields filled, workflow run completed. The existing franchise workflow did **not** fire
