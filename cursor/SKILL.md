---
name: uxr-planner
description: >-
  Plan, draft, and publish MYOB design research to Confluence. Invokes a
  research agent (methodology + planning rigour), a Confluence publisher agent
  (page creation), and — for experiments — a Miro slide agent (branded team
  share). Use when creating a new research plan, experiment, or discovery brief;
  when asked to "write up a CXR", "kick off an EXP", "create a research page",
  or "plan a study".
---

# UXR Planner

Research planning skill for **MYOB Design**. **Canonical path in design-playground:** `MYOB-Technology/design-playground/.cursor/skills/uxr-planner/` (Cursor version). The Claude version lives at `.claude/skills/uxr-planner/`.

Four chained phases. Run them **in order**. Do not skip a phase.

**Before any MCP call:** inspect the Confluence and Miro tool schemas available in your environment. Use Runlayer for all connectors: find the tool with Runlayer `search_tools`, then call it with `execute_tool` using the same arguments.

---

## Phase 0 — Pattern recognition

Classify the user's ask, then confirm with them before proceeding.

### Step 0: read linked context

For every Confluence page the user links (usage analysis, format examples, parent pages):

1. Fetch the page.
2. List its sub pages (descendants, depth 2) and read the relevant ones. If the page body is empty or only a container, read the sub pages first.
3. Say in one line what you read, so the user can point to anything missed.

### Step 1: auto-detect

From the message and any brief pasted, decide the most likely pattern:

| Pattern | Signals |
|---------|---------|
| **EXP** | Time-boxed test, diary study, metrics/guardrails, ship-and-learn, feature flag |
| **CXR** | The programme or hypothesis page: research questions mapped to hypotheses H1/H2/H3, methods table, outcomes; "phase 2", "discovery program". Always the parent of any PLAN page. Also used on its own for a single study (one page, with any discussion guide as a section inside it) |
| **PLAN** | A method page under a CXR: moderated workflow validation, prototype or concept sessions, with the discussion guide embedded. Never a standalone programme. Only used in a multi-method programme. Takes its parent CXR's ID plus the next sub-number (no ID of its own) |
| **SIG** | Ongoing signal-gathering and synthesis alongside CXR and EXP: log analysis, secondary research, telemetry reads, cross-study insight pulls, scoping reviews; used to identify patterns, sharpen hypotheses and inform future CXR and EXP streams |

If ambiguous, say which two patterns you are choosing between and why.

### Step 2: ask the user (do not proceed until answered)

Use the AskQuestion tool with **Questions 1 and 3 in a single call**, and ask Question 2 as a plain text question with no options. Then **stop and wait** for the user's reply before Phase 1.

```
Question 1 — Pattern:
  Prompt: "Which Confluence pattern should I use for this study?"
  Options:
    A — EXP (time-boxed experiment with metrics, guardrails, and results section)
    B — CXR (the research programme or hypothesis page, or a single study on one page)
    C — PLAN (a moderated-session method page under a CXR, with the discussion guide)
    D — SIG (signal-gathering and synthesis: log analysis, secondary research, telemetry reads, cross-study insight pulls, scoping reviews)
    E — Pick for me based on what I've described

Question 2 — Space (plain text, no options):
  Prompt: "What project space should the page live in?"
  Subheading (italics): "Ideally in a 'Research & Experimentation Workspace' within your Confluence project or team"
  The user answers with a space key or a link.

Question 3 — Scope:
  Prompt: "Is this a single study or multi-method?"
  Options:
    A — Single study (one page)
    B — Multi-method (a master plan page, plus an individual page for every method)
```

A single study gets one full CXR page, with any discussion guide as a section inside it. Either way, ask what usage data or telemetry already exists (pool, segments, open questions), because even a single study usually needs it for recruitment and research questions.

If the user picks **E** (pick for me) on pattern, use your auto-detect result and explain the choice briefly.
If the user answers Question 2 with a link, extract the space key from it. If they give neither, ask for the space key before proceeding. Question 2 has no fixed options, so resolve the `spaceId` and parent in Step 2b.

**If the pattern is SIG (chosen or auto-detected), ask one follow-up question before anything else:** which type is it? **A** secondary research, **B** telemetry read, **C** log analysis (a specific type of telemetry, kept separate), **D** cross-study insight pull, **E** scoping review. The type decides the page layout. SIG layouts are not defined yet: after the type is known, ask the user for the layout or a live example page of that type. Do not invent one, and do not call `createConfluencePage` for a SIG page until the user has confirmed the layout.

Store the answers as **session context** (`chosen_pattern`, `chosen_space`, `chosen_scope` and, for SIG, `chosen_sig_type`) and reference them in every subsequent phase.

### Step 2b: resolve space details

Once the space is confirmed, determine the correct `spaceId` and default `parentId` for that space.
Read [confluence-patterns.md](confluence-patterns.md) for the space lookup table.

### Step 2c: resolve the ID and title

Check for ID collisions across the whole Confluence site. Do not limit the search to a list of spaces: run it with no space filter so every space the user can see is covered. Pages in spaces the user cannot access are invisible to the search, so say so when reporting.

1. Build the proposed ID as prefix + separator + suffix + number (for example CXR_MCP02, where MCP is the suffix). The number is always two digits with a leading zero (03, not 3), even if the user types it without one. Existing conventions vary (CXR_GEN01, EXP-MCP01, CXR-BPA5:1, CXR006), so copy the separator in the user's examples and ask if unsure.
2. Search page titles with CQL. A plain title search on the suffix misses IDs with an underscore, because an underscore does not split words (title ~ "MCP02" will not find CXR_MCP02). Use prefix wildcards for every prefix plus the bare suffix: `type = page AND (title ~ "CXR_MCP02*" OR title ~ "EXP_MCP02*" OR title ~ "SIG_MCP02*" OR title ~ "MCP02*")`. The bare suffix catches hyphen and space forms such as EXP-MCP02. Prefixes: CXR, EXP, SIG, plus any other the user mentions. PLAN is a page type, not a prefix, so PLAN pages are found under CXR titles.
3. To find the next free number, list the whole suffix family across all prefixes (for example title ~ "CXR_MCP*", title ~ "SIG_MCP*", title ~ "EXP_MCP*", and the bare suffix for hyphen forms). The number is one running sequence per topic suffix across all prefixes, so searching the suffix shows the work in order. Take the highest number seen plus one. Page through the results until all are seen.
4. Classify the matches. A page with the same suffix and number under any prefix means the number is taken: use the next number. This does not apply when adding a research task to an existing study (item 6). Duplicates that already exist (SIG_MCP01 and EXP-MCP01 both use 01) predate this rule: leave them alone and count that number as used. List the other pages in the suffix family, with space names, as related pages to link.
5. Multi-method (`chosen_scope`): a master plan page with no sub-number (CXR_GEN01 Plan), plus an individual page for every method with its own sub-number (CXR_GEN01:1 Survey 1, CXR_GEN01:2 Survey 2). A PLAN page is a method page, so it always takes a sub-number under its parent CXR (CXR_MCP02:1 Moderated sessions). Single study: no sub-number. Sub-numbers are plain numbers with no leading zero (:4, not :04).
6. If the user is adding a research task to an existing multi-method study, keep that study's ID and take the highest existing sub-number plus one (CXR_GEN01:3, then :4, :5 and so on). Do not take a new study number. Find the highest sub-number by searching the study's ID (for example title ~ "CXR_GEN01*").
7. A findings (results) page reuses the sub-number of the method it reports on, so the two can be tracked together (CXR_GEN01:1 Survey 1 and CXR_GEN01:1 Survey 1: Findings). It never takes a new sub-number, and the pair is not a collision.
8. Show the proposed ID and every match (title and space name), and let the user override.

### Step 3: gap check

Based on the chosen pattern, identify what is missing from the user's description.
Only ask for fields that are actually needed for that pattern — do not ask for everything at once.

**EXP gaps to check:** driver/owner, research lead, target live date, target end date, TLDR (type + duration + sample), hypothesis, recruitment criteria, primary metrics (metric / target / source), guardrails (must-not), cross-functional dependencies, engineering effort, links (parent plan, dashboard, discussion guide).

**CXR gaps to check (the programme or hypothesis page, or a single study):** status, owner, research lead, timeline, overview (what + why), hypotheses H1/H2/H3 (each with prior art pointer), usage data / telemetry source (pool size, segments), methods table (method / what it gives / hypotheses it addresses / lead / status), outcomes (decisions this work must answer), related pages.

**PLAN gaps to check (a method page under a CXR):** parent CXR (if none exists yet, create the CXR first, then the PLAN), usage data / telemetry source (pool size, segments), goal, primary research objectives (2–3), secondary objectives (1–2), workflows/hypotheses being tested (if agentic), method, session format, measures (desirability / value / ease / comfort), interview guide outline, wrap-up questions. Background and programme-level hypotheses live on the parent CXR, so do not repeat them.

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
- Does the recruitment maths: ask target sample (n), eligible pool and expected conversion. Minimum invites = n / conversion. Conversion needed from the pool = n / pool. Flag when pool x conversion is below n and show the options (smaller n, higher conversion, wider pool). Example: n = 5 at 2% conversion needs 250 invites; a pool of 53 needs 9.4% conversion and expects about 1 complete.
- Pre-task or screener: the smaller the eligible pool, the less likely to recommend one. Do not add pre-work unless the pool and conversion can absorb the drop-off.

Output: an internal planning brief (not shown to the user unless asked). Use it as the source of truth for Phase 2.

---

## Phase 2 — Confluence publisher

Read [confluence-patterns.md](confluence-patterns.md) for the exact heading structure, table formats, and metadata conventions for each pattern.

### Creating the page

Call `createConfluencePage` (through Runlayer `execute_tool`) with:

- `cloudId`: `4fdd78ef-1f86-405c-ab28-40469e369529`
- `spaceId`: resolved from `chosen_space` — see space lookup table in confluence-patterns.md
- `parentId`: resolved from `chosen_space` + `chosen_pattern` — see space lookup table. For a PLAN page the parent is its CXR page
- `title`: the ID from Step 2c, then the title style in confluence-patterns.md (its example IDs may show an older style: Step 2c wins)
- `contentFormat`: `html`
- `body`: full page HTML matching the chosen pattern

After creating the page, share the page URL and ID with the user.

### Label rule

Every label on the page must be unique across the page. Never use the same prefix and number for two different things (for example D2 for a decision and D2 for a guide question). Use distinct families: RQ1.., H1.., Dec1.. for decisions, A1.. to E4 for guide questions. Check the whole page before publishing.

### If Atlassian MCP is unavailable

Do not skip rigour. Deliver:

1. Full page HTML in a fenced code block (or attached file) matching the chosen pattern
2. Suggested title, space key, and parent page ID
3. One-line instruction for manual paste into Confluence

Note in the completion message that the Miro phase was skipped due to missing MCP.

---

## Phase 3 — Index (not run by this skill)

Do not edit the research index. An automatic routine maintains it, with its own rules for what gets added. Do not add a row yourself. In the completion message, say that the index is maintained by that routine and not by this skill.

---

## Phase 4 — Miro slide (EXP pattern only)

Read [miro-agent.md](miro-agent.md) for the branded slide structure and Miro MCP tool usage.

Only runs when the pattern is **EXP**. Skip entirely for CXR, PLAN and SIG.

---

## Sequencing rules

- Always complete Phase 0 before starting Phase 1.
- Always complete Phase 1 before calling `createConfluencePage`.
- Run Phase 4 after Phase 2 completes.
- If `createConfluencePage` fails, do not run Phase 4.
- If Phase 4 (Miro) fails, report it but do not block the user — the Confluence page is the primary deliverable.

---

## Completion message

After all applicable phases, summarise in one short block:

1. **Pattern** and **space** used
2. **Confluence page** — title + URL (or HTML fallback note)
3. **Index** — not edited by this skill; maintained by the automatic routine
4. **Miro** — created / skipped / failed + retry hint (EXP only)
5. **Placeholders** — list any TBC fields the user should fill before sharing widely
