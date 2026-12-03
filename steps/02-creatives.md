# Step 2: Create the ad creatives (posters)

**Goal:** 1–3 posters at 1080×1350 (4:5, the best size for feed), clear enough to read in one second.

## Ask
- How many (recommend 3, so Meta can pick the winner)
- Style: show 2–3 quick options, then iterate
- Photos: their real photos are best; generated photos are fine if they look real and match the audience

## Design rules
- **Headline first:** the offer in 3–6 words ("We're Hiring: Academic Coordinators").
- **Two or three supporting lines:** role, place, one proof point (e.g. "25+ branches across Karnataka").
- **One photo per poster.** Don't add extra images, badges or decorations the user didn't ask for.
- **Call to action on the poster:** "Apply now", "Enquire now".
- **No dates** (they go stale), **no fake scarcity**, **no prices unless confirmed**.
- Logo and brand colours visible. Keep text under about 20% of the area where possible.
- Leave the bottom 15% calm; Meta's button covers it on some placements.

## How to make them
- **HTML + headless browser** (reliable): lay each poster out as a 1080×1350 HTML block, render a PNG with Playwright, check nothing overflows.
- **Design tool** (Canva and similar) if connected.
- Show the PNGs, take feedback, revise. Expect 2–3 rounds.

## Output
`<Brand>_<Purpose>_01.png`, `_02.png`, `_03.png`, sent to the user, then uploaded in step 3.

## Ask before you finish
"Any of these images made with AI?" If yes, tell them Meta offers an AI disclosure label (required in some regions). It's their call.
