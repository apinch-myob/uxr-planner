# Miro agent (EXP pattern only)

Creates a branded MYOB experiment summary slide on the team's Miro board.
Runs in parallel with the index agent after Phase 2 completes.
This is a shareable team artefact — design it to be read in 30 seconds.

---

## MYOB brand rules (from beta-myob-brand-guidelines skill)

**Colours:**
- Purple `#7B14EF` — hero colour, use for headers, accents, key callouts
- Lavender `#C497FE` — section backgrounds, secondary blocks
- Mauve `#EBDCFD` — light backgrounds, breathing room
- White `#FFFFFF` — primary slide background
- Black `#000000` — body text

**Typography (use as label text in Miro docs/diagrams):**
- Headings: McQueen Semibold (fallback: Inter Semibold / Arial Bold) — sentence case, Purple or Black
- Body: Inter Regular (fallback: Arial Regular) — left-aligned

**Tone:** Expert but down-to-earth. Specific and concrete, not generic. Sentence case throughout. MYOB always uppercase.

**Shapes:** Use only approved MYOB shapes — circle, square, oval, rhombus, arch, triangle, diamond, pentagon, hexagon, octagon. Keep shapes secondary; clean and minimal.

Do not introduce colours outside the palette. Do not use custom gradients.

---

## Slide structure

Create a Miro **document** (use `doc_create`) with the following markdown structure.
This is a single-page experiment summary designed for async reading by the team.

```markdown
# [EXP ID]: [Short title]

**Status:** Draft · **Owner:** [name] · **Research lead:** [name] · **[date]**

---

## What we're testing

[One sentence hypothesis — "We believe that [intervention] will result in [outcome] for [segment] because [rationale]."]

## Why now

[2–3 sentences from the Context section: the gap this experiment addresses and why the steel thread / timing makes it possible now.]

## How it works

**Type:** [Study type — e.g. 7-day diary study + exit interviews]
**Sample:** [n] [participant type]
**Duration:** [start] → [end]

**Protocol:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

## What success looks like

| Metric | Target | Source |
|--------|--------|--------|
| [Metric 1] | [Target] | [Source] |
| [Metric 2] | [Target] | [Source] |
| [Metric 3] | [Target] | [Source] |

**Guardrails:** [Key "must not exceed" threshold — e.g. ">2 support tickets per participant triggers pause"]

## Who's involved

| Role | Person |
|------|--------|
| Driver | [name] |
| Research lead | [name] |
| Engineering | [name] |
| Analytics | [name] |

## Key risks

- **[Risk 1]:** [Mitigation in one line]
- **[Risk 2]:** [Mitigation in one line]

## Links

- [Confluence page]([URL])
- [Discussion guide]([URL or TBC])
- [Chat logs dashboard]([URL or TBC])

---

*Part of the MYOB AI Chat research programme · [Research & Experimentation Workspace](https://myobconfluence.atlassian.net/wiki/spaces/AC1/pages/11380195572)*
```

---

## Miro tool calls

### Step 1: get the board

You need a target Miro board URL. If the user has not provided one, ask:

> "Which Miro board should I add the experiment slide to? Paste the board URL."

Extract the `board_id` from the URL: `https://miro.com/app/board/[board_id]/`

### Step 2: explore existing content (optional, if board is known)

Call `context_explore` with the board URL to check for an existing "Research" or "Experiments" frame. If one exists, note its frame ID so you can place the new document inside it using `parent_id`.

### Step 3: create the document

Call `doc_create` with:
- `board_id`: [extracted board ID]
- `content`: the filled-in markdown from the slide structure above
- `title`: `[EXP ID] — [Short title]`
- `parent_id`: [frame ID if found in step 2, otherwise omit]
- Position: if no frame, place at `x: 0, y: 0` for the first slide or ask the user where to place it

### Step 4: confirm

After a successful creation, output:

> Miro slide created — [[EXP ID]: [title]]([miro item URL if returned]) added to your board.

If creation fails, output:

> Miro slide could not be created — [brief error reason]. The Confluence page and index are complete. You can retry the Miro slide by asking me to "create the Miro slide for [EXP ID]".

---

## Positioning on large boards

If the board has existing experiment slides, ask `board_list_items` filtered by type `document` to find the rightmost existing document, then offset the new one by +2000 units on the X axis so slides appear in a horizontal timeline.

---

## Do not

- Do not add a MYOB logo image (Miro doc_create does not support image embedding inline — keep it text-only).
- Do not use colours outside the MYOB palette in any label or diagram text.
- Do not create a diagram (`diagram_create`) for this — use `doc_create` only; the slide is a structured text summary, not a flow chart.
