# uxr-planner

A **Cursor Agent Skill** that chains multiple reasoning phases to plan UX research, publish structured pages to **Atlassian Confluence**, update the team **research index**, and (for experiments) create a **MYOB-branded Miro** summary slide.

Use this skill when you want a repeatable workflow from a rough brief → rigorous planning artefact → living documentation in Confluence.

---

## What it does

The orchestrator ([`SKILL.md`](SKILL.md)) coordinates:

1. **Pattern classification** — Decides whether your brief fits an experiment (EXP), a multi-method discovery programme (CXR), or a moderated validation plan (PLAN), and gathers only the gaps that matter for that pattern.
2. **Research rigour** — Applies methodology checks (hypothesis form, method fit, recruitment risks, measurable metrics) via [`research-agent.md`](research-agent.md) before any writing.
3. **Confluence publishing** — Builds HTML that matches AC1-space conventions from [`confluence-patterns.md`](confluence-patterns.md) and creates the page via the Confluence MCP.
4. **Index maintenance** — Appends a row to the Research & Experimentation Workspace index using [`index-agent.md`](index-agent.md).
5. **Miro experiment slide (EXP only)** — Creates a branded experiment summary document on a Miro board using [`miro-agent.md`](miro-agent.md).

Confluence is the primary deliverable; Miro is a parallel, optional team-facing artifact. If Miro fails, Confluence + index updates should still succeed.

---

## Architecture (phased workflow)

Run phases **in order**. Do not skip Phase 0 or Phase 1 before publishing.

| Phase | Name | Role |
|-------|------|------|
| **0** | Pattern recognition | Auto-detect EXP / CXR / PLAN from the brief; confirm with the user; run a pattern-specific gap check. |
| **1** | Research agent | Validates framing, methods, metrics, and risks using [`research-agent.md`](research-agent.md). Produces an internal planning brief used as source of truth for drafting. |
| **2** | Confluence publisher | Emits pattern-accurate HTML and calls `createConfluencePage` (see Configuration). |
| **3** | Index updater | Reads the workspace index page, appends a new `<tr>`, and calls `updateConfluencePage` per [`index-agent.md`](index-agent.md). |
| **4** | Miro slide agent | **EXP pattern only.** Creates a structured MYOB-branded Miro document via MCP (`doc_create`). Skipped for CXR and PLAN. |

**Sequencing rules** (from the orchestrator):

- Finish Phase 0 → then Phase 1 → then Phase 2.
- After Phase 2 succeeds, run **Phase 3 and Phase 4 in parallel** (they are independent).
- If page creation fails, do **not** run Phase 3 or Phase 4.
- If Phase 4 fails, report it but do not block—the Confluence page remains the source of truth.

---

## Confluence patterns: EXP, CXR, PLAN

All HTML structures live in [`confluence-patterns.md`](confluence-patterns.md). Pick the pattern that matches the decision style of the work—not just the label someone used in chat.

| Pattern | When to use | Parent page (default in this skill) |
|---------|-------------|-------------------------------------|
| **EXP** | Time-boxed experiment or diary study; ship-and-learn; guardrails; primary metrics with targets; often feature-flag or engineering coupling; results section stubbed for post-study fill-in. | Experiments parent |
| **CXR** | Multi-method discovery or prototype evaluation programme; hypotheses **H1 / H2 / H3** with prior-art pointers; methods table (or multi-study sections); outcomes framed as decisions the programme must answer. | Research & Experimentation Workspace |
| **PLAN** | Moderated validation (e.g. workflow / agentic concepts); embedded discussion guide; numbered sections (Background → Goal → Objectives → Workflows & hypotheses → Approach → Interview guide); scoring table for desirability / value / usability / trust. | Research & Experimentation Workspace |

**Title conventions** (summarised):

- **EXP:** `EXPxxx [Short descriptor] — [Study type]`
- **CXR:** `CXRxxx: [Descriptive title] — [Study type]`
- **PLAN:** `[Product area] [study type] — [descriptor]`

---

## Installation

Copy this folder into your Cursor skills directory:

```bash
mkdir -p ~/.cursor/skills
cp -R /path/to/uxr-planner ~/.cursor/skills/uxr-planner
```

Ensure Cursor **Agent Skills** are enabled and the skill is discoverable (restart Cursor if needed).

---

## Prerequisites

| Requirement | Why |
|-------------|-----|
| **Atlassian Confluence MCP** (with tools such as `createConfluencePage`, `getConfluencePage`, `updateConfluencePage`) | Phase 2 and Phase 3 publish and patch pages programmatically. |
| **Miro MCP** (e.g. `doc_create`, optional `context_explore`, `board_list_items`) | Phase 4 experiment slides only. |
| **Cursor agent skills** | Loads [`SKILL.md`](SKILL.md) metadata and file-relative instructions. |

Optional but helpful:

- MYOB brand alignment for Miro output is documented inside [`miro-agent.md`](miro-agent.md) (purple palette, typography guidance).

---

## How to trigger the skill

The skill activates when your ask matches research planning intent. Example prompts:

- “Plan a two-week diary study for AI Chat with success metrics and guardrails—write it up as an **EXP**.”
- “Kick off **CXR** for semantic help layer discovery with H1–H3 and a methods table.”
- “Create a moderated **PLAN** for agentic workflow validation with objectives and interview guide sections.”
- “Write up a **CXR** page in Confluence from this brief: …”
- “Create the research page and update the **Research & Experimentation Workspace** index.”

The agent should still run **Phase 0** to confirm pattern choice when ambiguous.

---

## Repository layout

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | Orchestrator: phases 0–4, sequencing, MCP entry points. |
| [`research-agent.md`](research-agent.md) | Methodology engine for Phase 1 (hypothesis, methods, recruitment, metrics, risks). |
| [`confluence-patterns.md`](confluence-patterns.md) | Exact EXP / CXR / PLAN HTML structures and Confluence macro snippets. |
| [`index-agent.md`](index-agent.md) | Index table schema, row template, versioning rules for `updateConfluencePage`. |
| [`miro-agent.md`](miro-agent.md) | EXP-only Miro document template and MCP call sequence. |
| `README.md` | This overview and installation notes. |

---

## Configuration (replace for your organisation)

The Markdown sources contain **MYOB-internal defaults** for the AC1 Confluence space so the skill works out-of-the-box for that environment. **If you fork this skill**, replace these with your Cloud ID, space key, and parent page IDs.

| Setting | Value in this repo | Used in |
|---------|-------------------|---------|
| **Cloud ID** | `4fdd78ef-1f86-405c-ab28-40469e369529` | `SKILL.md`, `confluence-patterns.md`, `index-agent.md` |
| **Space key** | `AC1` | Same files |
| **Parent page — Experiments (EXP)** | `11423711674` | EXP pages |
| **Parent page — Research & Experimentation Workspace (CXR / PLAN)** | `11380195572` | CXR and PLAN pages; index target |
| **Index page ID** | `11380195572` | [`index-agent.md`](index-agent.md) |

To adapt the skill:

1. Search-and-replace the cloud ID and space key across the Markdown files (or centralise in one config file if you refactor).
2. Update parent IDs to match your folder hierarchy.
3. Update any hardcoded Confluence URLs (e.g. in [`index-agent.md`](index-agent.md), [`miro-agent.md`](miro-agent.md)) to your tenant hostname.

---

## Attribution

[`research-agent.md`](research-agent.md) is adapted from community methodology content (see file header for original source reference).
