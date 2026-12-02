# uxr-planner

An **Agent Skill** (Claude and Cursor) that chains multiple reasoning phases to plan UX research, publish structured pages to **Atlassian Confluence**, and (for experiments) create a **MYOB-branded Miro** summary slide.

Use this skill when you want a repeatable workflow from a rough brief to a rigorous planning artefact and living documentation in Confluence.

---

## What it does

The orchestrator ([`SKILL.md`](SKILL.md)) coordinates:

1. **Pattern classification:** Decides whether your brief fits an experiment (EXP), a research programme or single study (CXR), a moderated method page under a CXR (PLAN), or signal-gathering and synthesis work (SIG). It reads any linked Confluence pages, resolves a collision-free ID and title, and gathers only the gaps that matter for that pattern.
2. **Research rigour:** Applies methodology checks (hypothesis form, method fit, recruitment risks and recruitment maths, measurable metrics) via [`references/research-agent.md`](references/research-agent.md) before any writing.
3. **Confluence publishing:** Builds HTML that matches the conventions in [`references/confluence-patterns.md`](references/confluence-patterns.md) and creates the page via the Confluence connector.
4. **Miro experiment slide (EXP only):** Creates a branded experiment summary document on a Miro board using [`references/miro-agent.md`](references/miro-agent.md).

Confluence is the primary deliverable; Miro is an optional team-facing artefact. If Miro fails, the Confluence page still stands.

The skill does **not** edit the research index. An automatic routine maintains it.

---

## Architecture (phased workflow)

Run phases **in order**. Do not skip Phase 0 or Phase 1 before publishing.

| Phase | Name | Role |
|-------|------|------|
| **0** | Pattern recognition | Read linked context; auto-detect EXP / CXR / PLAN / SIG from the brief; confirm pattern, space and scope with the user; resolve the ID and title; run a pattern-specific gap check. |
| **1** | Research agent | Validates framing, methods, metrics, risks and recruitment maths using [`references/research-agent.md`](references/research-agent.md). Produces an internal planning brief used as source of truth for drafting. |
| **2** | Confluence publisher | Emits pattern-accurate HTML and calls `createConfluencePage` (see Configuration). |
| **3** | Index (not run by this skill) | Left to the automatic index routine. The skill reports this in its completion message. |
| **4** | Miro slide agent | **EXP pattern only.** Creates a structured MYOB-branded Miro document via MCP (`doc_create`). Skipped for CXR, PLAN and SIG. |

**Sequencing rules** (from the orchestrator):

- Finish Phase 0, then Phase 1, then Phase 2.
- Run Phase 4 after Phase 2 completes.
- If page creation fails, do **not** run Phase 4.
- If Phase 4 fails, report it but do not block. The Confluence page remains the source of truth.

---

## Confluence patterns: EXP, CXR, PLAN, SIG

All HTML structures and the ID and title conventions live in [`references/confluence-patterns.md`](references/confluence-patterns.md). Pick the pattern that matches the decision style of the work, not just the label someone used in chat.

| Pattern | When to use | Parent page (default in this skill) |
|---------|-------------|-------------------------------------|
| **EXP** | Time-boxed experiment or diary study; ship-and-learn; guardrails; primary metrics with targets; often feature-flag or engineering coupling; results section stubbed for post-study fill-in. | Experiments parent |
| **CXR** | The programme or hypothesis page: hypotheses **H1 / H2 / H3** with prior-art pointers, methods table, outcomes framed as decisions the programme must answer. Also used on its own for a single study. Always the parent of any PLAN page. | Research & Experimentation Workspace |
| **PLAN** | A moderated or concept-validation method page under a CXR, with the discussion guide embedded. Takes its parent CXR's ID plus the next sub-number. | The parent CXR page |
| **SIG** | Signal-gathering and synthesis: log analysis, secondary research, telemetry reads, cross-study insight pulls, scoping reviews. Layouts are not defined yet, so the skill asks for one before publishing. | Ask the user |

Titles follow the ID rules in `references/confluence-patterns.md` (prefix, separator, suffix, two-digit number, optional `:n` sub-number for multi-method studies).

---

## Installation

Copy this folder into your skills directory. For Cursor:

```bash
mkdir -p ~/.cursor/skills
cp -R /path/to/uxr-planner ~/.cursor/skills/uxr-planner
```

Ensure Agent Skills are enabled and the skill is discoverable (restart the app if needed).

---

## Prerequisites

| Requirement | Why |
|-------------|-----|
| **Atlassian Confluence connector** (with tools such as `createConfluencePage`, `getConfluencePage`, `searchConfluenceUsingCql`) | Phase 0 collision checks and Phase 2 publishing. |
| **Miro connector** (e.g. `doc_create`, optional `context_explore`, `board_list_items`) | Phase 4 experiment slides only. |
| **Agent skills enabled** | Loads [`SKILL.md`](SKILL.md) metadata and file-relative instructions. |

The skill is written to reach connectors through Runlayer (`search_tools`, then `execute_tool`).

Optional but helpful:

- MYOB brand alignment for Miro output is documented inside [`references/miro-agent.md`](references/miro-agent.md) (purple palette, typography guidance).

---

## How to trigger the skill

The skill activates when your ask matches research planning intent. Example prompts:

- "Plan a two-week diary study for AI Chat with success metrics and guardrails, and write it up as an **EXP**."
- "Kick off **CXR** for semantic help layer discovery with H1 to H3 and a methods table."
- "Create a moderated **PLAN** under CXR_MCP02 for agentic workflow validation with objectives and interview guide sections."
- "Write up a **CXR** page in Confluence from this brief: ..."

The agent still runs **Phase 0** to confirm pattern, space and scope before drafting.

---

## Repository layout

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | Orchestrator: phases 0 to 4, sequencing, ID resolution, completion message. |
| [`references/research-agent.md`](references/research-agent.md) | Methodology engine for Phase 1 (hypothesis, methods, recruitment, metrics, risks). |
| [`references/confluence-patterns.md`](references/confluence-patterns.md) | Space lookup, ID and title conventions, and the EXP / CXR / PLAN / SIG page structures with Confluence macro snippets. |
| [`references/miro-agent.md`](references/miro-agent.md) | EXP-only Miro document template and MCP call sequence. |
| `README.md` | This overview and installation notes. |

---

## Configuration (replace for your organisation)

The Markdown sources contain **MYOB-internal defaults** so the skill works out-of-the-box for that environment. **If you fork this skill**, replace these with your Cloud ID, space keys, and parent page IDs.

| Setting | Value in this repo | Used in |
|---------|-------------------|---------|
| **Cloud ID** | `4fdd78ef-1f86-405c-ab28-40469e369529` | `SKILL.md`, `references/confluence-patterns.md` |
| **Space keys** | `AC1`, `SD1` (plus RES and EDR, which need a lookup) | `references/confluence-patterns.md` |
| **Parent page: Experiments (EXP), AC1** | `11423711674` | EXP pages |
| **Parent page: Research & Experimentation Workspace (CXR), AC1** | `11380195572` | CXR pages |

To adapt the skill:

1. Search-and-replace the cloud ID and space keys across the Markdown files (or centralise in one config file if you refactor).
2. Update parent IDs to match your folder hierarchy.
3. Update any hardcoded Confluence URLs (e.g. in [`references/miro-agent.md`](references/miro-agent.md)) to your tenant hostname.

---

## Attribution

[`references/research-agent.md`](references/research-agent.md) is adapted from community methodology content (see file header for original source reference).
