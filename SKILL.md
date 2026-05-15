---
name: uxr-planner
description: >-
  Plan, draft, and publish MYOB AI Chat research studies to Confluence.
  Invokes a research agent (methodology + planning rigour), a Confluence
  publisher agent (page creation + index update), and — for experiments — a
  Miro slide agent (branded team share). Use when creating a new research plan,
  experiment, or discovery brief; when asked to "write up a CXR", "kick off an
  EXP", "create a research page", or "plan a study".
---

# UXR Planner

Four chained agents. Run them in order. Do not skip a phase.

## Phase 0 — Pattern recognition

Classify the user's ask, then confirm with them before proceeding.

### Step 1: auto-detect

From the message and any brief pasted, decide the most likely pattern:

| Pattern | Signals |
|---------|---------|
| **EXP** | Time-boxed test, diary study, metrics/guardrails, ship-and-learn, feature flag |
| **CXR** | Multi-method discovery or prototype evaluation, hypotheses H1/H2/H3, "phase 2", "discovery program" |
| **PLAN** | Moderated workflow validation, prototype session, embedded discussion guide, single-method study |

If ambiguous, say which two patterns you are choosing between and why.

### Step 2: ask the user

Use the AskQuestion tool with **two questions in a single call**:

```
Question 1 — Pattern:
  Prompt: "Which Confluence pattern should I use for this study?"
  Options:
    A — EXP (time-boxed experiment with metrics, guardrails, and results section)
    B — CXR (multi-method research/discovery programme with hypotheses)
    C — PLAN (moderated sessions / concept validation with discussion guide)
    D — Pick for me based on what I've described

Question 2 — Space:
  Prompt: "Which Confluence space should the page be created in?"
  Options:
    A — AC1 (AI Chat / Spoke team)
    B — RES (Design Research)
    C — EDR (Enterprise Design Research)
    D — SD1 (Service Design / Creative Disruption Lab)
    E — A different space (I'll tell you)
```

If the user picks D on pattern, use your auto-detect result and explain the choice briefly.
If the user picks E on space, ask them to provide the space key before proceeding.

Store both answers as **session context** — `chosen_pattern` and `chosen_space` — and reference them in every subsequent phase.

### Step 2b: resolve space details

Once the space is confirmed, determine the correct `spaceId` and default `parentId` for that space.
Read [confluence-patterns.md](confluence-patterns.md) for the space lookup table.

### Step 3: gap check

Based on the chosen pattern, identify what is missing from the user's description.
Only ask for fields that are actually needed for that pattern — do not ask for everything at once.

**EXP gaps to check:** driver/owner, research lead, target live date, target end date, TLDR (type + duration + sample), hypothesis, recruitment criteria, primary metrics (metric / target / source), guardrails (must-not), cross-functional dependencies, engineering effort, links (parent plan, dashboard, discussion guide).

**CXR gaps to check:** status, owner, research lead, timeline, overview (what + why), hypotheses H1/H2/H3 (each with prior art pointer), methods table (method / what it gives / hypotheses it addresses / lead / status), outcomes (decisions this work must answer), related pages.

**PLAN gaps to check:** background, goal, primary research objectives (2–3), secondary objectives (1–2), workflows/hypotheses being tested (if agentic), method, session format, measures (desirability / value / ease / comfort), interview guide outline, wrap-up questions.

Surface only missing fields as a short bulleted list. If the user says "fill in what you can", use placeholder text and flag each one clearly.

---

## Phase 1 — Research agent

Read [research-agent.md](research-agent.md) for the full methodology engine.

This phase applies rigour to the gap-checked brief before any writing:
- Validates hypothesis framing ("We believe … will result in … because …")
- Checks methodology selection is appropriate for the question type
- Flags recruitment criteria risks (power users / stated vs revealed preference)
- Confirms success metrics are measurable from a real data source
- Surfaces risk/mitigation gaps for EXP pattern

Output: an internal planning brief (not shown to the user unless asked). Use it as the source of truth for Phase 2.

---

## Phase 2 — Confluence publisher

Read [confluence-patterns.md](confluence-patterns.md) for the exact heading structure, table formats, and metadata conventions for each pattern.

### Creating the page

Use `createConfluencePage` with:
- `cloudId`: `4fdd78ef-1f86-405c-ab28-40469e369529`
- `spaceId`: resolved from `chosen_space` — see space lookup table in confluence-patterns.md
- `parentId`: resolved from `chosen_space` + `chosen_pattern` — see space lookup table in confluence-patterns.md
- `title`: follow the naming convention from confluence-patterns.md
- `contentFormat`: `html`
- `body`: full page HTML matching the chosen pattern

After creating the page, hand the new page URL and ID to Phase 3.

---

## Phase 3 — Index updater

Read [index-agent.md](index-agent.md) for instructions on updating the Research & Experimentation Workspace index.

Runs after every successful page creation regardless of pattern.

---

## Phase 4 — Miro slide (EXP pattern only)

Read [miro-agent.md](miro-agent.md) for the branded slide structure and Miro MCP tool usage.

Only runs when the pattern is **EXP**. Skip entirely for CXR and PLAN.

---

## Sequencing rules

- Always complete Phase 0 before starting Phase 1.
- Always complete Phase 1 before calling `createConfluencePage`.
- Run Phase 3 and Phase 4 in parallel after Phase 2 completes — they are independent.
- If `createConfluencePage` fails, do not run Phase 3 or Phase 4.
- If Phase 4 (Miro) fails, report it but do not block the user — the Confluence page is the primary deliverable.
