# MPB AI Grading Co-pilot Prototype

> **A working multimodal AI-agent demo built for the MPB Senior Product Manager interview by [Ali Mahmoud (TheGlocalPM)](https://www.linkedin.com/in/theglocalpm/).**

**Live demo:** [add your Bolt.new deployment URL here] *(see [DEMO.md](DEMO.md) for instructions)*

The Warehouse Specialist photographs a camera, picks a grade, and **submits**. *Only then* does Claude Vision run — comparing the photos against MPB's reference set per grade tier. If the AI **agrees**, the workflow continues silently. If the AI **disagrees**, the Specialist sees the disagreement reason and decides whether to revise.

**The design principle this prototype embodies: AI as co-pilot, never autograder.**

---

## Why this is different from a typical AI grading product

Most teams would put the AI *before* the human grade — suggesting "AI thinks: Excellent" while the Specialist is still deciding. This anchors the human, and over months turns Specialists into AI rubber-stampers. The grading **is** the product for MPB; once that judgment erodes, the trust moat goes with it.

This prototype enforces a different pattern, validated by **5 of 6 stakeholders** in my simulated workshop (and **confirmed in production** by Vestiaire Collective's Lead PM in a primary research interview):

> **The Specialist commits first. The AI runs after. The AI only speaks when it disagrees.**

Silent when agreeing. Specific when disagreeing. Specialist still owns the final call.

## What it demonstrates

| Capability | How it shows up |
|---|---|
| **Multimodal vision LLM pattern** | Claude evaluates photos against reference images held in context per grade tier |
| **Bolt.new conversational UI build** | The whole interface built through Bolt.new prompts (JD-stated tool) |
| **Reference-set design** | 4 grade tiers × representative photos held in API context — no model training |
| **Post-submission flag-on-disagreement** | The "co-pilot, never autograder" pattern, enforced in UX |
| **Cost-asymmetric thresholds** | Stricter disagreement-flagging on entry-tier items (where misgrading hurts most) |

## Architecture

![MPB Grading Co-pilot Architecture](architecture.png)

**Three components:**

1. **Bolt.new UI (laptop)** — Specialist uploads 4 photos (front, back, top, bottom), reads the grade rubric, picks a grade, hits Submit.
2. **n8n Cloud workflow** — Receives photos + grade + item metadata; builds a multimodal prompt to Claude with reference photos for each grade tier in context.
3. **Claude Vision API** — Returns `{ ai_agrees, ai_grade, confidence, disagreement_reason }`. The UI flags only on disagreement.

## Live demo

The UI is deployed on Bolt.new — open the URL above, upload the [sample photos](sample-photos/) (Sony A7 III and Nikon D750 sets included), and walk through a submission.

> **Note:** Because the Bolt.new endpoint and its associated n8n webhook are live during the 2026 MPB interview window, please don't load-test the demo. The endpoints will be rotated after the interview period.

## What's in this repo

```
.
├── architecture.png            # System architecture diagram
├── BUILD-GUIDE.md              # Full step-by-step build (~6 hours of work captured)
├── reference-photos/           # The "AI's textbook" — held in API context per request
│   ├── like-new/
│   ├── excellent/
│   ├── good/
│   └── well-used/
└── sample-photos/              # Demo input photos
    ├── sony-a7iii-{front,back,top,down}.jpg
    └── nikon-d750-{front,back,top,down}.jpg
```

**Reference photos** are the key design choice: the AI doesn't have an internal "grading model" — it judges by comparison to MPB's published reference set held in API context. This means the rubric is owned by MPB, editable by MPB, and the AI is a comparator rather than a black box. (The build guide explains why this is configuration, not model training.)

## Stack

- **Bolt.new** — conversational UI build (JD-stated tool)
- **n8n Cloud** — workflow orchestration (JD-stated tool)
- **Claude Vision API** (Anthropic, claude-sonnet-4 multimodal) — image comparison + structured output
- **Reference photo set** — MPB's grading textbook, held in API context per request

## Build guide

The full ~6-hour build walkthrough — Bolt.new prompting sequence, n8n multimodal workflow, base64 handling gotchas, reference-set loading strategy — is in [BUILD-GUIDE.md](BUILD-GUIDE.md). Written as I built it.

## About the broader discovery

This prototype is one of **three** I shipped during an 11-day structured discovery for the MPB Sr PM role.

- **P1: Ragehooks** — [github.com/AliMahmoud15486/mpb-ragehook-prototype](https://github.com/AliMahmoud15486/mpb-ragehook-prototype) — FullStory → n8n → Claude → Jira
- **P2: Smart Pricing AI** — [github.com/AliMahmoud15486/mpb-pricing-ai-prototype](https://github.com/AliMahmoud15486/mpb-pricing-ai-prototype) — structured-output LLM decisioning
- **P3: AI Grading Co-pilot** — this repo — multimodal vision, "co-pilot never autograder"

For the deck or the 40-page report: [ali.mahmoud@datajar.co](mailto:ali.mahmoud@datajar.co).

---

**Author:** [Ali Mahmoud / TheGlocalPM](https://www.linkedin.com/in/theglocalpm/)
**Built:** June 2026
**License:** MIT
