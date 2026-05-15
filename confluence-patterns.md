# Confluence patterns

Cloud ID (all spaces): `4fdd78ef-1f86-405c-ab28-40469e369529`

## Space lookup table

Use `chosen_space` from Phase 0 to resolve the correct `spaceId` and default parent page IDs.

| Space option | Space key | spaceId | Default EXP parentId | Default CXR / PLAN parentId |
|---|---|---|---|---|
| AC1 — AI Chat / Spoke | `AC1` | `11363319977` | `11423711674` (Experiments) | `11380195572` (Research & Experimentation Workspace) |
| RES — Design Research | `RES` | search for space | ask user for parent page | ask user for parent page |
| EDR — Enterprise Design Research | `EDR` | search for space | ask user for parent page | ask user for parent page |
| SD1 — Service Design / CDL | `SD1` | `11813454440` | ask user for parent page | `11814404650` (CDL experiments folder) |
| Custom | user-provided | use `getConfluenceSpaces` to look up | ask user for parent page | ask user for parent page |

**If the spaceId or parentId is unknown:** call `getConfluenceSpaces` to list accessible spaces and find the correct `spaceId`. Then ask the user: *"Which page in [space] should this sit under? Paste the page URL or title."* — use `searchConfluenceUsingCql` with `space = "[key]" AND title ~ "[search term]"` to resolve the page ID from their answer.

**If the user provides a page URL**, extract the page ID from the URL path (the numeric segment, e.g. `/pages/11380195572/`).

---

Three patterns. Match the HTML body exactly to the chosen pattern.

---

## Pattern A — EXP (experiment / diary / ship-and-learn)

**Title convention:** `EXPxxx [Short descriptor] — [Study type]`
Example: `EXP01A Chat Ledger - Experiment`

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

## Pattern B — CXR (research / discovery programme)

**Title convention:** `CXRxxx: [Descriptive title] — [Study type]`
Example: `CXR005: Semantic Help Layer — Prototype Research`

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

Bulleted links to: parent CXR (if any), Research & Experimentation Workspace, prior CXR pages, PRD, agentic planning pages if relevant.

---

## Pattern C — PLAN (moderated / concept validation with discussion guide)

**Title convention:** `[Product area] [study type] — [descriptor]`
Example: `AI Chat agentic workflows – Discovery plan`

**Parent page ID:** `11380195572` (Research & Experimentation Workspace)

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
