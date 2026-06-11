# 10c — Prototype 3: AI Grading Co-pilot Build Guide (Step-by-Step)

**Prototype:** H-3.1.2 / H-2.1.2 — AI defect-detection as post-submission Specialist co-pilot
**Build time:** 6–10 hours (recommended: 2 focused sessions of 3–5 hrs each)
**Difficulty:** ⭐⭐⭐⭐ (highest — adds multimodal vision, Bolt.new conversational building, and the post-submission design constraint)
**What you'll demo:** An Operative App UI (mockup of MPB's internal warehouse tool). Specialist sees a kit awaiting grading. They inspect → enter their grade → click "Submit Grade." **AI runs in background.** If AI agrees → silent green pass. If AI disagrees → flag panel appears with AI's suggested grade + reasoning + reference photos. Specialist either confirms or revises. **Demonstrates "AI as co-pilot, never autograder"** — the design principle 5 of 6 workshop stakeholders converged on.

---

## Architecture

```
       Bolt.new UI (your laptop)                  n8n Cloud workflow                  Claude Vision API
┌──────────────────────────────────┐          ┌──────────────────────┐           ┌──────────────────┐
│ MPB Operative App — Grading      │          │ 1. Webhook (POST)    │           │ Claude Sonnet 4.6│
│ • Item card (Sony A7 III, etc)   │          │ 2. Set (build vision │           │ vision-capable    │
│ • Photo upload (3-5 images)      │          │    prompt + b64 imgs)│   ───>    │ multimodal model  │
│ • Specialist grade dropdown      │          │ 3. Claude Vision API │           │                   │
│ • Submit Grade button            │          │ 4. Code (parse)      │           └──────────────────┘
│ • AI co-pilot panel (hidden by   │          │ 5. Respond to Webhook│
│   default; appears on disagree)  │          │    (First Incoming)  │
└──────────────────────────────────┘          └──────────────────────┘
                │                                      │
                │  POST /grading-copilot               │
                │  body: {photos[], specialist_grade,  │
                │         item_metadata}               │
                └──────────────────────────────────────┘
                                                       │
                ◄──────────────────────────────────────┘
                  JSON: {ai_grade, ai_agrees, reasoning, defects_observed, confidence}
```

**Key design constraints (LOCKED — don't deviate):**
1. **AI runs POST-submission, never pre-** (Specialist grades FIRST without AI influence)
2. **AI never auto-decides** (Specialist always has final call; AI just flags disagreement)
3. **Silent on agreement** (no interruption when AI agrees — keeps workflow fast)
4. **Confidence visible when disagreement** (Specialist can weigh AI's confidence in their decision)

These constraints are the workshop's consensus (`08-hypotheses-workshop.md`) — they're the design that 5 of 6 stakeholders converged on. Reflect them in the UI and in the demo pitch.

---

## Before you start — checklist

- [ ] **P1 + P2 shipped** — your n8n + Claude + frontend muscle is established
- [ ] **Bolt.new account** active (signed up 2026-06-07)
- [ ] **n8n Cloud account** active (same as P1 + P2)
- [ ] **Anthropic API key** active (same as P1 + P2)
- [ ] **3–8 used camera photos** for the demo (see Part B for sourcing)

---

## Build sequence — 4 parts

| Part | What | Time | Reuses |
|---|---|---|---|
| **A** | Set up n8n vision-grading workflow | 60 min | P2 patterns: Webhook → Set → Claude → Code → Respond |
| **B** | Source sample photos + reference photo library | 30 min | Camera photos from MPB or eBay |
| **C** | Build the UI in Bolt.new (the big one) | 3–6 hrs | New — conversational AI building |
| **D** | Wire UI → n8n + test | 1–2 hrs | Combining the pieces |

Recommended split: **Session 1** = Parts A + B (90 min, mostly familiar). **Session 2** = Parts C + D (4–8 hrs, mostly Bolt.new work).

---

## Part A — n8n vision-grading workflow (60 min)

Same skeleton as P2, with two key differences:
1. The Claude API call uses vision (accepts images)
2. The Code node compares Specialist's grade vs AI's grade

### Step A1 — Create new workflow

1. n8n Cloud → **New workflow**
2. Rename: **"MPB AI Grading Co-pilot"**

### Step A2 — Add Webhook trigger

1. **Webhook** node
2. Configure:
   - **HTTP Method:** `POST`
   - **Path:** `mpb-grading`
   - **Authentication:** None
   - **Respond:** `Using 'Respond to Webhook' Node` (same as P2)
3. Click "Listen for Test Event"

### Step A3 — Add Set node to build the vision prompt

1. **Set** node, rename **"Build vision prompt"**
2. Mode: `Manual Mapping` • Include Other Input Fields: `ON`
3. Add field `prompt_content` (String):

```
You are an expert MPB grading assistant for used photography and videography equipment. Your role is to act as a POST-SUBMISSION SECOND OPINION on a Product Specialist's grade — NEVER as the primary grader.

# Grading rubric (5 grades, cosmetic-only — all items must be 100% functional)

- **Like New**: Indistinguishable from new. No visible wear. Original packaging often included.
- **Excellent**: Minor signs of light handling. Subtle marks invisible at normal viewing distance.
- **Good**: Visible cosmetic wear but no impact on use. Light scratches, minor paint loss on edges.
- **Well Used**: Significant cosmetic wear. Multiple scratches, visible brassing, worn rubber grips.
- **Heavily Used**: Extensive wear, often with cosmetic damage. Function unaffected but appearance is significantly degraded.

# Your task

The Specialist has already inspected the item and assigned a grade. You will review the photos and either:
- **AGREE** with the Specialist's grade (silently — no override)
- **DISAGREE** and suggest a different grade (raise a flag for Specialist re-review)

CRITICAL DESIGN PRINCIPLE: You are NOT the grader. The Specialist owns the final decision. You exist to catch cases where the photo evidence appears to contradict the assigned grade — providing a safety net at the entry tier where misgrading cost is highest.

# Output format

Return ONLY a JSON object with these exact fields. No markdown, no code fences.

- `ai_grade`: one of "Like New", "Excellent", "Good", "Well Used", "Heavily Used" — your independent assessment from the photos
- `specialist_grade`: echo the Specialist's grade as provided
- `ai_agrees`: boolean — `true` if `ai_grade` matches `specialist_grade`, `false` otherwise
- `confidence`: float 0.0–1.0 — your confidence in `ai_grade` (low = blurry/insufficient photos)
- `reasoning`: ONE sentence explaining your grade assessment, citing specific photo evidence (e.g., "I see visible brassing on the top plate and noticeable rubber grip wear, consistent with Well Used.")
- `defects_observed`: array of strings — specific defects you can see (e.g., ["rubber grip scuffing", "LCD scratches"])
- `key_factor`: the single most important visual factor that drove your assessment

# Item context

- Model: {{ $json.body.model }}
- Category: {{ $json.body.category }}
- Specialist's grade: {{ $json.body.specialist_grade }}
- Specialist's notes (if provided): {{ $json.body.specialist_notes }}
- Shutter count (if applicable): {{ $json.body.shutter_count }}

# Important reminder

You are reviewing the Specialist's work, NOT replacing it. If the photos are unclear or ambiguous, set confidence low. Bias toward AGREE on borderline cases — the Specialist saw the item in person; you only have photos. Only DISAGREE when photo evidence clearly contradicts the assigned grade.
```

Click Execute Step.

### Step A4 — Add Claude Vision HTTP Request

1. **HTTP Request** node, rename **"Claude — vision grading"**
2. Configure:
   - **Method:** `POST`
   - **URL:** `https://api.anthropic.com/v1/messages`
   - **Authentication:** Generic Credential → Header Auth → reuse `Anthropic API` credential
   - **Send Headers:** ON; add:
     - `anthropic-version` = `2023-06-01`
     - `content-type` = `application/json`
   - **Send Body:** ON, `JSON`

3. **JSON Body** (notice the new pattern: multimodal `content` array with images):

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 800,
  "messages": [
    {
      "role": "user",
      "content": {{ JSON.stringify(
        [
          {
            "type": "text",
            "text": $json.prompt_content
          }
        ].concat(
          ($json.body.photos || []).map(function(b64) {
            return {
              type: "image",
              source: {
                type: "base64",
                media_type: "image/jpeg",
                data: b64.replace(/^data:image\/[a-z]+;base64,/, '')
              }
            };
          })
        )
      ) }}
    }
  ]
}
```

> 💡 **What this expression does:** Claude's vision API takes a `content` array mixing text and images. The expression builds that array dynamically: 1 text block (the prompt) + N image blocks (one per photo). The `.replace()` strips the `data:image/jpeg;base64,` prefix that browsers add when converting Files to base64 — Claude wants the raw base64 only.

Click Execute Step — should succeed once you have a test event with photos. (For now it'll fail without photos; we'll test fully later.)

### Step A5 — Add Code node

1. **Code** node, mode **Run Once for All Items**
2. Paste:

```javascript
// Parse Claude's response
const claudeResponse = $input.first().json;
const textResponse = claudeResponse.content[0].text;
const cleanJson = textResponse.replace(/```json\n?|\n?```/g, '').trim();
const parsed = JSON.parse(cleanJson);

// Pull original item metadata
const itemData = $('Webhook').first().json.body;

return {
  json: {
    // From Claude
    ai_grade: parsed.ai_grade,
    specialist_grade: parsed.specialist_grade,
    ai_agrees: parsed.ai_agrees,
    confidence: parsed.confidence,
    reasoning: parsed.reasoning,
    defects_observed: parsed.defects_observed,
    key_factor: parsed.key_factor,
    // From original item
    model: itemData.model,
    item_id: itemData.item_id,
    // Metadata
    timestamp: new Date().toISOString()
  }
};
```

### Step A6 — Add Respond to Webhook

1. **Respond to Webhook** node
2. **Respond With:** **`First Incoming Item`** (lesson from P2 — never use JSON mode here)
3. **Response Code:** `200`

### Step A7 — Activate (no curl sanity test for vision workflows)

1. Toggle workflow **Active**
2. Copy the Production URL (`https://YOUR-INSTANCE.app.n8n.cloud/webhook/mpb-grading`)
3. **Skip the curl sanity test for this prototype.**

> ⚠️ **Why skip the sanity test:** Vision workflows can't be sanity-tested with placeholder base64 strings — Claude's vision API has a strict base64 validator that rejects most ad-hoc placeholders. The cleanest validation path is end-to-end through the Bolt.new UI in Part D, where the browser's FileReader API produces guaranteed-valid base64 from real photos.
>
> **If you want a wiring sanity check before building the UI** (optional), use a real photo from your `sample-photos/` folder, base64-encoded properly:
>
> ```bash
> # Mac terminal — base64-encode a real photo with no line wrapping
> base64 -i /path/to/sample-photos/sony-a7iii-front.jpg | tr -d '\n' > /tmp/photo-b64.txt
>
> curl -X POST 'YOUR_GRADING_PRODUCTION_URL' \
>   -H 'Content-Type: application/json' \
>   -d "{
>     \"item_id\": \"GRD-TEST-001\",
>     \"model\": \"Sony Alpha A7 III\",
>     \"category\": \"camera_body\",
>     \"specialist_grade\": \"Excellent\",
>     \"specialist_notes\": \"Sanity test\",
>     \"shutter_count\": 24300,
>     \"photos\": [\"$(cat /tmp/photo-b64.txt)\"]
>   }"
> ```
>
> This sends a real photo (guaranteed valid base64) and Claude will return a real assessment. **But honestly — skip and move to Bolt.new.** The end-to-end test there is more useful and more demo-shaped.

---

## Part B — Source sample photos (30 min)

You need 3–8 real-looking used camera photos for the demo. Two sources:

### Option 1 — Use MPB's own product photos (recommended)

1. Browse mpb.com/used-cameras
2. Find listings for the items in your demo (Sony A7 III, Fujifilm X-T4, Canon EOS R5, etc.)
3. Right-click each photo → "Save image as…" → save to `prototypes-folder/sample-photos/`
4. Rename: `sony-a7iii-front.jpg`, `sony-a7iii-back.jpg`, etc.

> 💡 **Why MPB's photos:** they're the closest to what your AI co-pilot would see in production. Real used cameras, varied wear states, photographed in MPB's light-tent setup. Don't redistribute (intellectual property) but for a personal interview demo it's fair use.

### Option 2 — Use stock / eBay used camera photos

If MPB's photos feel off, alternatives:
- eBay (search "used Sony A7 III") — varied condition states
- Unsplash (free) — but mostly new-condition shots
- Reddit /r/photography classifieds — mixed condition

Aim for:
- **3 photos per item** showing different angles (front body, back/LCD, signs of wear)
- **2–3 items total** for the demo (one clear "Excellent", one with visible wear that an Specialist might grade "Good", one ambiguous)

### Optional — Reference photo library

For the demo's "Rubric Reference" panel (mentioned in the workshop H-3.1.1 hypothesis), prep:
- 3–4 reference photos per grade tier ("here's what Excellent looks like for an A7 III")
- These get loaded INTO the Bolt.new UI as a separate panel

For a v0 demo you can SKIP the reference panel and add it later. The core demo is the AI co-pilot flagging disagreement.

### File organization

Suggested structure:
```
prototypes-folder/
├── mpb-ragehook-demo.html
├── mpb-pricing-ai-demo.html
├── sample-photos/
│   ├── sony-a7iii-excellent-front.jpg
│   ├── sony-a7iii-excellent-back.jpg
│   ├── sony-a7iii-excellent-detail.jpg
│   ├── fuji-xt4-good-front.jpg
│   ├── fuji-xt4-good-back.jpg
│   ├── canon-r5-ambiguous-1.jpg
│   ├── canon-r5-ambiguous-2.jpg
│   └── canon-r5-ambiguous-3.jpg
└── reference-photos/  (optional for v0)
    ├── like-new/
    ├── excellent/
    ├── good/
    ├── well-used/
    └── heavily-used/
```

---

## Part C — Build the UI in Bolt.new (3–6 hours)

**This is the new part.** Bolt.new is conversational — you don't write code, you tell Bolt what to build and refine through conversation.

### The build approach

You'll give Bolt a **sequence of prompts**, each adding a layer:
1. Scaffold the basic Operative App UI
2. Add the photo upload + Specialist grading flow
3. Wire the "Submit Grade" → n8n webhook → AI response flow
4. Polish the AI co-pilot panel (the agree/disagree states)
5. (Optional) Add the reference-photos panel

**Don't try to one-shot it.** Bolt produces better results when you build incrementally and review each step.

### Step C1 — Create a new Bolt.new project

1. Go to **bolt.new**
2. Sign in
3. Start a new project
4. In the chat box, paste **Prompt 1** below (the scaffold prompt)
5. Hit Send — Bolt will generate the initial React code + render the UI

### Prompt 1 — Scaffold the UI (5 min after submit; ~10–15 min of Bolt thinking)

```
Build a React + TypeScript + Tailwind CSS single-page application for an internal warehouse tool at MPB (used photography equipment marketplace). This is the "MPB Operative App — Grading Station" used by Product Specialists.

# Layout (single page, no routing)

**Header bar (top):**
- Left: MPB logo placeholder text "MPB" + subtitle "Operative App — Grading Station"
- Right: A "Brighton Warehouse" badge (small pill) + a fake user avatar with name "Elena Schmidt, Senior Specialist"
- Background: dark grey (#1f2937)
- Text: white

**Main content (3-column layout, all visible at once):**

Column 1 (left, 30% width) — Item card:
- Title: "Item in your queue"
- Sample item data hardcoded:
  - Model: Sony Alpha A7 III
  - Category: Camera body (interchangeable lens)
  - Intake date: 2026-06-10
  - Seller's self-declared grade: "Excellent"
  - Shutter count: 24,300
  - Seller's notes: "Minor wear on rubber grip; all functions tested OK"
- Visual: clean card with thin border, white background

Column 2 (middle, 40% width) — Photo workspace:
- Title: "Inspection photos"
- A dropzone / file input accepting 1–8 image files (drag-drop preferred but file input works)
- Below the dropzone: thumbnails of uploaded images, with X button to remove each
- Caption text: "Upload 3–5 photos covering front, back, mount, and any wear areas"

Column 3 (right, 30% width) — Specialist grading panel:
- Title: "Your grade"
- A select dropdown labeled "Cosmetic grade" with options: Like New, Excellent, Good, Well Used, Heavily Used (default: Excellent to match seller's declaration)
- A textarea labeled "Specialist notes (optional)" — 3 lines
- A prominent "Submit Grade" button — full width, green (#059669), white text, bold

**Below the main 3-column grid:**
A hidden panel (don't render yet) for the AI Co-pilot response. We'll add this in the next prompt.

# Styling

- Use Tailwind utility classes throughout
- Body background: light grey (#fafbfc)
- Cards: white background, 1px solid #e5e7eb border, 8px rounded corners, padding 20px
- Font: system-ui, font-size 14px base
- Headings: font-bold, color #1a1a1a
- Use icons from lucide-react where helpful (e.g., upload icon in the dropzone)

# State (use React useState)

- `specialistGrade: string` (default 'Excellent')
- `specialistNotes: string` (default '')
- `photos: File[]` (default [])

# Behavior

- Photos upload doesn't actually do anything yet (next prompt wires this up)
- "Submit Grade" button is enabled only when photos.length >= 1
- Clicking Submit Grade just logs to console for now: console.log({ grade, notes, photoCount })

Don't add the AI integration yet. Just get the visual scaffold right. Make it look polished — this is for an interview demo.
```

After Bolt finishes building:
- **Verify in the preview pane** (Bolt shows a live preview): does the layout look right?
- If something's off (wrong colors, wrong layout), give Bolt a follow-up like "make the header darker and the Submit Grade button green-600 in tailwind"
- Iterate 1–2 times if needed; don't over-polish at this stage

### Step C2 — Wire photo upload + base64 conversion

Once the scaffold looks right, send **Prompt 2:**

```
Add photo upload functionality:

1. When the user drops or selects image files, store them in the photos state
2. Show thumbnail previews (use URL.createObjectURL for preview rendering)
3. Convert each image to base64 in the background (utility function `fileToBase64(file: File): Promise<string>`) and store the base64 array in a new state variable `photosBase64: string[]`
4. The base64 strings should include the data: URI prefix (i.e., they look like "data:image/jpeg;base64,...")
5. Add a remove button (X icon) on each thumbnail
6. Limit total uploads to 8 photos; show a small warning if user tries to add more
7. Show file size next to each thumbnail (kB)

Keep all other UI unchanged. The Submit Grade button should still just console.log for now.
```

After Bolt finishes:
- Drop in a real used-camera photo from your `sample-photos/` folder
- Thumbnail should appear
- Open DevTools console → click Submit Grade → confirm you see the data logged

### Step C3 — Wire the n8n webhook call

Send **Prompt 3:**

```
Now wire the Submit Grade button to call an n8n webhook:

1. At the top of the file, add a constant: const WEBHOOK_URL = 'PASTE_YOUR_N8N_URL'; (I'll replace it manually)
2. When Submit Grade is clicked:
   - Set a loading state isSubmitting = true
   - POST a JSON body to WEBHOOK_URL with these fields:
     - item_id: 'GRD-DEMO-001' (hardcoded for now)
     - model: 'Sony Alpha A7 III'
     - category: 'camera_body'
     - specialist_grade: (the dropdown value)
     - specialist_notes: (the textarea value)
     - shutter_count: 24300
     - photos: (the photosBase64 array)
   - Await the response, parse JSON
   - The response is an array — unwrap with: const data = Array.isArray(raw) ? raw[0] : raw;
   - Store the AI response in a state variable: aiResponse
   - Set isSubmitting = false
3. While isSubmitting, show a loading overlay on the right panel saying "AI is reviewing your grade..."
4. After the response arrives, render a new "AI Co-pilot Review" panel below the 3-column grid (we'll style it in the next prompt)
5. The AI Co-pilot panel should display the raw aiResponse JSON for now (we'll polish later)

Keep all other behavior unchanged.
```

### Step C4 — Design the AI Co-pilot panel

Send **Prompt 4:**

```
Polish the AI Co-pilot panel. It has two states based on aiResponse.ai_agrees:

**State 1 — AI AGREES (ai_agrees === true):**
- Show a SUBTLE green strip across the bottom of the page
- Content: ✓ checkmark icon + text "AI confirms your grade. {ai_grade}." in green (#059669)
- Small text below: "Confidence: {confidence as percent}"
- No interruption to workflow; Specialist can proceed

**State 2 — AI DISAGREES (ai_agrees === false):**
- Show a PROMINENT yellow/amber panel below the main grid
- Background: #fef3c7 with #d97706 left border (4px wide)
- Layout (3 columns inside this panel):

  Left column — AI's assessment:
  - Heading: "AI Co-pilot — Second Opinion" (orange/amber #d97706)
  - "Your grade: {specialistGrade}" 
  - "AI suggests: {ai_grade}" (in bold)
  - "AI confidence: {confidence}%"
  
  Middle column — Reasoning:
  - Heading: "Reasoning"
  - One sentence: {reasoning}
  - Below: "Defects observed:" + list of {defects_observed}
  - Below: "Key factor: {key_factor}"
  
  Right column — Specialist action:
  - Heading: "Your decision"
  - Subtext: "AI is advisory only. You have the final call."
  - Two buttons (stacked):
    - "Keep my grade ({specialistGrade})" — outlined button, default
    - "Revise to AI suggestion ({ai_grade})" — solid amber button

Both buttons just console.log their choice for now.

CRITICAL UX RULES (enforce):
- The AI panel ONLY appears AFTER Submit Grade is clicked
- Before that, NO AI suggestion is visible anywhere on the page
- The Specialist must NOT see the AI's grade until they commit their own
- The "Keep my grade" button is the default action (avoid steering the Specialist toward AI override)

Use lucide-react icons where they help (CheckCircle for agreement, AlertTriangle for disagreement).
```

After Bolt finishes, test the disagreement state by temporarily hard-coding the response. You can also test against your n8n webhook with real photos.

### Step C5 — Final polish (iterate as needed)

Possible follow-up prompts based on what you see:

```
Make the photos column show a 2x2 grid of thumbnails instead of a single row.
```

```
Add a "Reset" button at the top right that clears photos, notes, and aiResponse so the demo can be re-run.
```

```
Make the AI Co-pilot panel slide in from the bottom with a smooth animation when it appears.
```

```
Add a small "Rubric Reference" toggle button next to the grade dropdown. When clicked, show a side drawer with placeholder photos labeled by grade (Like New, Excellent, Good, etc.). Use placeholder colored rectangles for now; we'll add real reference photos later.
```

Don't feel like you need ALL of these. The MUST-HAVE flow:
- Upload photos
- Pick grade
- Submit
- See AI co-pilot panel (agree or disagree state)

The nice-to-haves (rubric reference panel, animations, reset button) only matter if you have time.

---

## Part D — Wire UI → n8n + test end-to-end (1–2 hours)

### Step D1 — Update the webhook URL

In Bolt.new, find the line:
```typescript
const WEBHOOK_URL = 'PASTE_YOUR_N8N_URL';
```

Replace with your n8n Cloud production URL from Step A7.

Bolt will hot-reload the preview automatically.

### Step D2 — End-to-end test

1. Upload 3 photos of a used camera (e.g., Sony A7 III with visible wear)
2. Pick a grade — start with a grade that you think MATCHES the photos
3. Click Submit Grade
4. Wait 4–8 seconds for AI response
5. Expected: green "AI confirms your grade" strip appears

Now test the DISAGREE case:
1. Reset
2. Upload the SAME wear-showing photos
3. Pick a grade that's CLEARLY wrong (e.g., "Like New" for a visibly worn camera)
4. Click Submit Grade
5. Expected: yellow AI disagreement panel appears with AI's suggested correction

### Step D3 — Verify the design constraints

The most important demo signal is that AI is **post-submission**. Verify in the UI:

- [ ] Before clicking Submit, NO AI suggestion is visible anywhere
- [ ] The AI panel ONLY appears AFTER the Specialist commits their grade
- [ ] When AI disagrees, the Specialist sees: their grade + AI's suggested grade + reasoning
- [ ] The default action is "Keep my grade" (not "Revise to AI") — avoiding bias toward AI

If any of these are off, give Bolt a corrective prompt:
```
The AI panel is showing before Submit Grade is clicked. It should be completely hidden until after the user clicks Submit.
```

### Step D4 — Deploy from Bolt.new

Bolt.new can deploy to a public URL (Netlify integration):

1. In Bolt's UI, click "Deploy" or look for a Netlify deploy option
2. Confirm — Bolt deploys the app to `https://your-project-name.netlify.app` (or similar)
3. **Save the deployed URL** — this is your live demo link

For the interview, you'll open this URL on your laptop (so the demo isn't dependent on your local dev server running).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Photos uploaded but Claude returns empty/error | Base64 prefix not stripped | Verify the `.replace(/^data:image\/[a-z]+;base64,/, '')` in n8n Step A4 |
| Claude returns "I cannot see the image" | Image too small or wrong MIME type | Use jpeg/png, at least 200×200 pixels |
| n8n webhook times out | Vision API call too slow with too many images | Limit to 4 photos for first test; vision API is 5–15 sec per call |
| AI always agrees regardless of grade | Prompt is too lenient | In Step A3 prompt, soften the "bias toward AGREE" sentence; add "Be willing to disagree when photo evidence is clearly inconsistent" |
| AI always disagrees | Prompt is too strict | Add more reference examples in the prompt; soften the disagreement bar |
| Webhook returns 413 Payload Too Large | Photos too big in base64 | In Bolt's code, resize images to max 1024×1024 before base64 encoding |

---

## What to show in the demo (90-second pitch)

When you demo this to MPB:

1. **Set the design constraint (15 sec):**
   > "From my workshop, 5 of 6 stakeholders converged on one design principle: AI is post-submission co-pilot, never autograder. The grading IS the product. Watch how that constraint shapes the UI."

2. **Show the Operative App (10 sec):**
   > "This is Brighton workstation. Elena's Sony A7 III queue. She inspects, photographs, grades — all without AI input."

3. **Upload photos + pick grade — match case (20 sec):**
   > Upload photos. Pick "Excellent" (which matches the wear pattern visible). Click Submit.
   > Wait 4 seconds.
   > Subtle green confirmation strip appears.
   > "AI silently confirms. Specialist's workflow uninterrupted. ~95% of items go this path."

4. **Reset, then disagree case (25 sec):**
   > Upload same photos. This time pick "Like New" (wrong for what's visible). Click Submit.
   > Yellow disagreement panel appears.
   > "AI flags: 'I see visible brassing and rubber grip wear, suggesting Good not Like New.' Reasoning cited, defects listed, confidence shown. Specialist has two buttons — Keep My Grade is the default."

5. **Close (10 sec):**
   > "Built lean with Claude vision + few-shot prompting in the system prompt — no custom model training. €40-80K Year 1 vs €800K-1M for a custom-ML path. 4-8 month payback per my business case."

---

## When you're done

Update the Progress log in `10-prototypes-overview.md`:

| P3 AI Grading Co-pilot | _start date_ | _v0 working date_ | _polished date_ | Bolt.new deployed URL + n8n Cloud workflow | Notes |

Then tell me: **"P3 shipped. All three working. Ready for the demo script."**

I'll write `10d-demo-script.md` — the 5-minute live demo script combining all three prototypes into one interview-ready story.

---

## Cross-references

- `09-business-cases.md` Business Case #2 — the €40–80K Year 1 lean LLM approach
- `08-hypotheses-workshop.md` — the 5-of-6 stakeholder convergence on the post-submission design
- `08b-top3-selection.md` — why this is the flagship LLM demo
- `10a` + `10b` — n8n patterns you're reusing
- `10-prototypes-overview.md` — master plan + progress log
