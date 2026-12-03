# Step 6: Create the instant form

**Goal:** a short form inside Facebook and Instagram that qualifies people and collects name and phone.

The Meta Ads MCP has **no tool to create instant forms**. Build it in **Meta Business Suite → All tools → Instant forms → Create form** with the browser, or walk the user through it.

## Form settings
| Section | Value |
|---|---|
| Form name | `<Brand> <Purpose> <Place> <Mon YYYY>` |
| Form type | **More volume** (default) or **Higher intent** (adds a review step). SMS code (phone verification) **off** unless the user wants it. |
| Intro | Headline: the offer in one line. Description: 2–3 lines saying what it is, where, and "takes about a minute, our team will call you". Keep the time claim honest. |
| Questions | 3–5 multiple choice first, then 0–2 short answers (see `templates/form-questions.md`) |
| Contact details | Full name, then Phone number. Remove Email unless needed. Phone required. |
| Contact description (required) | "We use your details only to contact you about this <application/enquiry>." |
| Privacy policy | A URL that **loads** (check it), plus link text, e.g. "Read our privacy policy" |
| Ending | "Thanks, your <application/enquiry> is in." + "Our team will contact you by phone about the next step." Optional website button. |

## Browser tips (Business Suite is a React app)
- Typing into fields can fail silently. Set values with the native setter:
  ```js
  const set=(el,v)=>{Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(el,v);el.dispatchEvent(new Event('input',{bubbles:true}));};
  ```
  (use `HTMLTextAreaElement.prototype` for text areas)
- Confirm with the **preview panel text**, not the input boxes: the preview shows what React actually stored.
- Click **Save draft** often. The user may edit the same form at the same time. If you see their changes, keep them.

## Publish
Click **Create form** / **Publish** only when the privacy URL loads. Then open the form in the list and copy the **Form ID** (Form details → Form ID).

## Verify
The form shows **Active** in the list, the questions and contact fields match what you agreed, and you have the form ID.
