# Confluence patterns

Cloud ID (all spaces): `4fdd78ef-1f86-405c-ab28-40469e369529`

## Space lookup table

Use `chosen_space` from Phase 0 to resolve the correct `spaceId` and default parent page IDs. Only AC1 has known IDs; resolve any other space by lookup.

| Space | Space key | spaceId | Default EXP parentId | Default CXR parentId |
|---|---|---|---|---|
| AC1 (AI Chat / Spoke team) | `AC1` | `11363319977` | `11423711674` (Experiments) | `11380195572` (Research & Experimentation Workspace) |
| Any other space | user-provided | use `getConfluenceSpaces` to look up | ask user for parent page | ask user for parent page |

Question 2 in SKILL.md has no fixed options: the user gives a space key or a link, ideally for a "Research & Experimentation Workspace" within their Confluence project or team. A PLAN page's parent is always its CXR page, never the workspace root.

**If the spaceId or parentId is unknown:** call `getConfluenceSpaces` to list accessible spaces and find the correct `spaceId`. Then ask the user: *"Which page in [space] should this sit under? Paste the page URL or title."* — use `searchConfluenceUsingCql` with `space = "[key]" AND title ~ "[search term]"` to resolve the page ID from their answer.

**If the user provides a page URL**, extract the page ID from the URL path (the numeric segment, e.g. `/pages/11380195572/`).

---

## ID and title conventions

Step 2c in SKILL.md finds the next free number. This section says how an ID is built and how it appears in a title.

**ID = prefix + separator + suffix + number.** Example: `CXR_MCP02`.

**PLAN is a page type, not a prefix.** A PLAN page is a moderated or concept validation method page that sits under a CXR. It uses its parent CXR's ID plus the next sub-number (for example `CXR_MCP02:1`) and has no ID of its own.

| Part | Meaning | Example |
|---|---|---|
| Prefix | The kind of work. `CXR`: research or discovery programme (including a single, hypothesis-led study). `EXP`: experiment (diary study, ship-and-learn). `SIG`: the space for ongoing signal-gathering and synthesis work that sits alongside CXR and EXP. It covers log analysis, secondary research, telemetry reads, cross-study insight pulls and scoping reviews. It is used to identify patterns, sharpen hypotheses and inform future CXR and EXP streams (for example `SIG_GEN01` scoping review, `SIG_MCP01` insights). | `CXR` |
| Separator | Copy the style already used for that prefix on live pages: `_` for CXR and SIG (`CXR_MCP02`, `SIG_GEN01`), `-` for EXP (`EXP-MCP01`). | `_` |
| Suffix | A short topic code, the same across prefixes. | `MCP` |
| Number | Always two digits with a leading zero (`03`, not `3`), even if someone types it without one. One running sequence per suffix across all prefixes, so searching the suffix lists the work in order. Duplicates that already exist (`SIG_MCP01` and `EXP-MCP01` both use 01) are left alone and count as used. | `02` |

**Sub-number `:n` (multi-method studies only).** When one study has several methods (research tasks), each method page, including every PLAN page, takes a colon and a sub-number after the ID. The study's master plan or parent page has no sub-number. Sub-numbers are plain numbers with no leading zero (`:4`, not `:04`).

| Page | Title | Reads as |
|---|---|---|
| Plan or parent page | `CXR_GEN01 Plan: [title]` | the study |
| Method page 1 | `CXR_GEN01:1 Survey 1` | study 01, method 1 |
| Findings page for method 1 | `CXR_GEN01:1 Survey 1: Findings` | study 01, method 1 (same sub-number as its method) |
| Method page 2 | `CXR_GEN01:2 Survey 2` | study 01, method 2 |
| Any ID with a sub-number | `CXR_MCP03:4` | suffix MCP, study 03, method 4 |

A single study has no sub-number.

**Adding a research task to an existing multi-method study:** keep that study's ID and take the highest existing sub-number plus one (`CXR_GEN01:3`, then `:4`, `:5` and so on). Do not take a new study number. Never give a different method an existing sub-number, and never renumber.

**Findings pages:** a findings (results) page reuses the sub-number of the method it reports on, so the two can be tracked together (`CXR_GEN01:1 Survey 1` and `CXR_GEN01:1 Survey 1: Findings`). It never takes a new sub-number.

---

Four patterns. Match the HTML body exactly to the chosen pattern.

---

## Pattern A — EXP (experiment / diary / ship-and-learn)

**Title convention:** `EXP-[SUFFIX][NN]: [Descriptive title]` (see ID and title conventions)
Example: `EXP-MCP01: MCP First Users Diary study`

**Parent page ID:** `11423711674`

**Page structure (in order):**

### 1. Metadata table (first element, no heading before it)

```html
<table>
  <tbody>
    <tr><th>Driver</th><td>[name]</td></tr>
    <tr><th>Approver</th><td>[name]</td></tr>
    <tr><th>Contributors</th><td>[names]</td></tr>
    <tr><th>Team Responsible</th><td>[team]</td></tr>
    <tr><th>Target Live Date</th><td>[date]</td></tr>
    <tr><th>Target End Date</th><td>[date]</td></tr>
    <tr><th>Informed</th><td>[stakeholders]</td></tr>
    <tr><th>Status</th><td>DRAFT</td></tr>
  </tbody>
</table>
```

### 2. TLDR

Short bullet list: study type, dates, sample size, primary analysis surface, key links (dashboard, spreadsheet if known).

### 3. Context

Why this study exists. Problem framing. Prior research referenced by name (e.g. "moderated research sessions in CXR001"). Named limitation the study addresses.

### 4. Hypothesis

Single blockquote paragraph:

> We believe that **[intervention]** will result in **[measurable outcome]** for **[segment]** because **[rationale grounded in prior evidence]**.

### 5. Experiment Design

`<h2>Experiment Design</h2>`

Fields: Type, Duration, Sample Size, Recruitment Criteria (bulleted), Why [recruitment rationale], Incentive, Protocol (numbered steps).

### 6. Success Metrics

`<h2>Success Metrics</h2>`

**Primary:** table with columns `# | Metric | What We're Measuring | Target | Source`

**Secondary / Qualitative:** table with columns `Metric | What We're Measuring | Source`

**Guardrails:** table with columns `Metric | Must Not... | Source`

### 7. Effort & Timeline

`<h2>Effort &amp; Timeline</h2>`

Plain paragraphs: Research Setup estimate, Engineering Dependency, Dev Effort, Deployment Risks, Cross-Functional Dependencies (named people not just teams).

### 8. Risks & Mitigation

`<h2>Risks &amp; Mitigation</h2>`

Table: `Risk | Impact | Mitigation`

### 9. Data Collection & Analysis Plan

`<h2>Data Collection &amp; Analysis Plan</h2>`

Two subsections: **Automated (passive)** and **Manual (active)**, then **Output** bullets.

### 10. Links

`<h2>Links</h2>`

Bulleted list. Use placeholder text `[Link — TBC]` for anything not yet available. Always include: parent experiment plan, steel thread / delivery timeline, chat logs dashboard, recruitment criteria, interview discussion guide, evals framework, research board.

### 11. Results (stub — filled in post-study)

`<h2>Results</h2>`

```html
<h3>Key Metrics</h3>
<ul>
  <li><strong>Query Clusters Identified:</strong> — (target: ≥X)</li>
  <li><strong>Engagement Persistence:</strong> —% (target: ≥X%)</li>
  <li><strong>Novel Questions:</strong> —% (target: ≥X%)</li>
</ul>
<h3>Observations</h3>
<p><em>To be completed post-study.</em></p>
```

---

## Pattern B — CXR (research / discovery programme, or a single study)

**Title convention:** `CXR_[SUFFIX][NN]: [Descriptive title]` (see ID and title conventions)
Multi-method: master plan page `CXR_[SUFFIX][NN] Plan: [title]`, plus an individual page for every method `CXR_[SUFFIX][NN]:[n] [Method]` (a PLAN page is one of these method pages)
Example: `CXR_MCP02: MCP user interviews (medium and high frequency)`

**Parent page ID:** `11380195572` (Research & Experimentation Workspace)

**Page structure (in order):**

### 1. Opening status line

Blockquote, no heading:

```html
<blockquote>
  <strong>Status:</strong> [Draft / Planning / Active / Complete] &nbsp;
  <strong>Owner:</strong> [name] &nbsp;
  <strong>Research lead:</strong> [name] &nbsp;
  <strong>Timeline:</strong> [TBC / month year]
</blockquote>
```

### 2. Overview

`<h2>Overview</h2>`

What this research is, what the primary question is, what it connects to on the roadmap or a parent CXR/PRD. One or two paragraphs.

### 3. Hypotheses

`<h2>Hypotheses</h2>`

One `<h3>` per hypothesis (H1, H2, H3). Each contains:
- Italicised prior-art pointer: `<em>Prior: CXR001</em>`
- Hypothesis statement in plain prose
- Bold prior-art note: `<strong>Prior art:</strong> [finding or page]`

### 4. Research Methods

`<h2>Research Methods</h2>`

For small programmes (1–2 methods): one `<h3>` per study (Study A, Study B). Each has: Method, Lead, Type, plain description, numbered research questions.

For large programmes (3+ methods): a table — `# | Method | What it gives us | Hypotheses | Lead | Status` — then an outcome section.

### 5. Segmentation (if applicable)

`<h2>Segmentation</h2>`

Short rationale + table: `Cohort | Profile | Expected needs`

### 6. Scope and Constraints

`<h2>Scope and Constraints</h2>`

Use an info/note callout (Confluence panel) for the key constraint. Plain paragraphs for additional constraints. Be explicit about what this study is NOT testing.

### 7. Outcomes

`<h2>Outcomes</h2>`

Numbered list of questions this programme must be able to answer at close.

### 8. Next Steps

`<h2>Next Steps</h2>`

Table: `Step | Owner` — or Open Questions as a bulleted list for large programmes.

### 9. Related Pages

`<h2>Related Pages</h2>`

Bulleted links to: child PLAN and method pages, parent CXR (if any), Research & Experimentation Workspace, prior CXR pages, PRD, agentic planning pages if relevant.

---

## Pattern C — PLAN (moderated / concept validation method page under a CXR)

A PLAN page is a method page. It always sits under a CXR page and is only used in a multi-method programme. A single study stays one CXR page with any discussion guide as a section inside it.

**Title convention:** `CXR_[SUFFIX][NN]:[n] [Descriptive title]` (the parent CXR's ID plus the next sub-number; see ID and title conventions)
Example: `CXR_MCP02:1 Moderated sessions: AI Chat agentic workflows`

**Parent page ID:** the parent CXR page. If no CXR exists yet, create it first.

Background and programme-level hypotheses live on the parent CXR, so section 1 below links to them rather than repeating them.

**Page structure (numbered top-level sections):**

```
1. Background
2. Goal
3. Research objectives  (Primary / Secondary subsections)
4. Workflows & hypotheses  (hypothesis template + scoring table)
5. Approach  (5.1 Method, 5.2 Measures & signals)
6. Interview guide  (6.1 Intro, 6.2 Workflow loops, 6.3 Wrap-up)
```

### Hypothesis template (inside section 4)

For each workflow/concept being tested:

> **For** [user segment] **when** they [job/scenario], **an [feature/agent] that** [actions] **will** [improve outcome], **as measured by** [signal/metric].

### Scoring table (inside section 4)

Columns: `Workflow / idea | Hypothesis | Prototype | Desirability | Value | Usability | Trust & control`

Cells start empty (to be filled post-session).

### Measures (inside section 5.2)

For each session, capture ratings (1–5) for: Desirability, Value, Ease, Comfort. Each with a "why" prompt.

### Interview guide structure (section 6)

- **6.1 Intro (5–8 mins):** purpose statement script, consent, context questions
- **6.2 Workflow loops (~30 mins):** for each workflow — scenario intro (1–2 min), task in prototype (4–5 min), quick ratings (1–2 min)
- **6.3 Wrap-up (5 mins):** cross-workflow ranking, blockers, open "what else" question

---

## Pattern D — SIG (signal-gathering and synthesis)

**Title convention:** `SIG_[SUFFIX][NN]: [Descriptive title]` (see ID and title conventions). Sub-numbers follow the same rules as other prefixes.
Example: `SIG_GEN01: Scoping review Project Genesis: Employing Businesses`

**Parent page ID:** ask the user for the parent page.

**Step 1: determine the type.** A SIG page is one of five types, and the type decides the page layout:

- secondary research
- telemetry read
- log analysis (a specific type of telemetry, kept as its own type)
- cross-study insight pull
- scoping review

Ask which one (SKILL.md, Phase 0) and store it as `chosen_sig_type`.

**Step 2: layout.** SIG layouts are not defined in this file yet. After the type is known, ask the user for the layout or a live example page of that type. Do not invent one. When a layout is agreed, add it here under its type.

---

## HTML conventions (all patterns)

- Use `<h2>` for top-level sections, `<h3>` for subsections.
- Tables use `<table><tbody><tr><th>` for headers and `<td>` for data.
- Bullet lists: `<ul><li>` — never use `<ol>` for unordered content.
- Numbered lists: `<ol><li>`.
- Bold: `<strong>`. Italic: `<em>`. Strikethrough (for revised dates): `<s>`.
- Confluence info panel (for callouts/constraints):
  ```html
  <ac:structured-macro ac:name="info">
    <ac:rich-text-body><p>[content]</p></ac:rich-text-body>
  </ac:structured-macro>
  ```
- Status macro (for DRAFT / PLANNING / ACTIVE labels):
  ```html
  <ac:structured-macro ac:name="status">
    <ac:parameter ac:name="colour">Yellow</ac:parameter>
    <ac:parameter ac:name="title">DRAFT</ac:parameter>
  </ac:structured-macro>
  ```
  Colour options: `Yellow` = Draft/Planning, `Blue` = Active, `Green` = Complete, `Red` = Blocked.
