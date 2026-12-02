# uxr-planner

A **Cursor Agent Skill** that chains several reasoning phases to plan UX research, publish structured pages to **Atlassian Confluence**, and (for experiments) create a **MYOB-branded Miro** summary slide. The Claude version of this skill lives at `.claude/skills/uxr-planner/` in the same repo and follows the same rules.

Use this skill when you want a repeatable workflow from a rough brief to a rigorous planning artefact to living documentation in Confluence.

---

## What it does

The orchestrator ([`SKILL.md`](SKILL.md)) coordinates:

1. **Pattern classification:** decides whether your brief fits an experiment (EXP), a research programme or single study (CXR), a moderated method page under a CXR (PLAN), or signal-gathering work (SIG), and gathers only the gaps that matter for that pattern.
2. **Research rigour:** applies methodology checks (hypothesis form, method fit, recruitment risks and maths, measurable metrics) via [`research-agent.md`](research-agent.md) before any writing.
3. **Confluence publishing:** builds HTML that matches the conventions in [`confluence-patterns.md`](confluence-patterns.md) and creates the page through Runlayer.
4. **Miro experiment slide (EXP only):** creates a branded experiment summary document on a Miro board using [`miro-agent.md`](miro-agent.md).

Confluence is the primary deliverable; Miro is an optional team-facing artefact. If Miro fails, the Confluence page is still complete.

This skill does **not** edit the research index. An automatic routine maintains it.

---

## Architecture (phased workflow)

Run phases **in order**. Do not skip Phase 0 or Phase 1 before publishing.

| Phase | Name | Role |
|-------|------|------|
| **0** | Pattern recognition | Read linked pages, auto-detect EXP / CXR / PLAN / SIG, ask three questions (pattern, space, scope), resolve the ID, run a pattern-specific gap check. |
| **1** | Research agent | Validates framing, methods, metrics, risks and recruitment maths using [`research-agent.md`](research-agent.md). Produces an internal planning brief. |
| **2** | Confluence publisher | Emits pattern-accurate HTML and calls `createConfluencePage` through Runlayer. |
| **3** | Index | Not run by this skill. An automatic routine maintains the index. |
| **4** | Miro slide agent | **EXP pattern only.** Creates a structured MYOB-branded Miro document via `doc_create`. Skipped for CXR, PLAN and SIG. |

**Sequencing rules:**

- Finish Phase 0, then Phase 1, then Phase 2.
- After Phase 2 succeeds, run Phase 4 (EXP only).
- If page creation fails, do not run Phase 4.
- If Phase 4 fails, report it but do not block: the Confluence page remains the source of truth.

---

## The three questions in Phase 0

1. **Pattern:** EXP, CXR, PLAN, SIG, or pick for me.
2. **Space:** "What project space should the page live in?" Ideally in a "Research & Experimentation Workspace" within your Confluence project or team. There are no fixed options: answer with a space key or a link.
3. **Scope:** single study (one page) or multi-method (a master plan page, plus an individual page for every method).

---

## Confluence patterns: EXP, CXR, PLAN, SIG

All HTML structures and the ID rules live in [`confluence-patterns.md`](confluence-patterns.md). Pick the pattern that matches the decision style of the work, not just the label someone used in chat.

| Pattern | When to use | Parent page |
|---------|-------------|-------------|
| **EXP** | Time-boxed experiment or diary study; ship-and-learn; guardrails; primary metrics with targets; results section stubbed for post-study fill-in. | Experiments parent (AC1) |
| **CXR** | The programme or hypothesis page: hypotheses H1 / H2 / H3 with prior-art pointers, methods table, outcomes framed as decisions. Also used alone for a single study. | Research & Experimentation Workspace |
| **PLAN** | A moderated-session method page under a CXR, with the discussion guide embedded. Only used in a multi-method programme. | The parent CXR page |
| **SIG** | Signal-gathering and synthesis: log analysis, secondary research, telemetry reads, cross-study insight pulls, scoping reviews. Layouts are not defined yet, so the skill asks you for one. | Ask the user |

**IDs and titles:** an ID is prefix + separator + suffix + number, for example `CXR_MCP02` or `EXP-MCP01`. A PLAN has no ID of its own: it takes its parent CXR's ID plus the next sub-number, for example `CXR_MCP02:1`. See the ID and title conventions in [`confluence-patterns.md`](confluence-patterns.md).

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
| **Runlayer** connected in Cursor | All connectors are used through Runlayer (`search_tools`, then `execute_tool`). |
| **Atlassian Confluence tools** reachable through Runlayer (such as `createConfluencePage`, `searchConfluenceUsingCql`) | Phase 0 searches for ID collisions and Phase 2 publishes pages. |
| **Miro tools** reachable through Runlayer (such as `doc_create`, optional `context_explore`, `board_list_items`) | Phase 4 experiment slides only. |
| **Cursor agent skills** | Loads [`SKILL.md`](SKILL.md) metadata and file-relative instructions. |

MYOB brand guidance for Miro output is documented inside [`miro-agent.md`](miro-agent.md).

---

## How to trigger the skill

The skill activates when your ask matches research planning intent. Example prompts:

- "Plan a two-week diary study for AI Chat with success metrics and guardrails, and write it up as an **EXP**."
- "Kick off a **CXR** for semantic help layer discovery with H1 to H3 and a methods table."
- "Create a moderated **PLAN** under CXR_MCP02 for agentic workflow validation."
- "Write up a **CXR** page in Confluence from this brief: ..."
- "Start a **SIG** scoping review for Project Genesis."

The agent still runs Phase 0 to confirm the pattern when it is ambiguous.

---

## Repository layout

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | Orchestrator: phases 0 to 4, ID resolution, sequencing, completion message. |
| [`research-agent.md`](research-agent.md) | Methodology engine for Phase 1 (hypothesis, methods, recruitment, metrics, risks). |
| [`confluence-patterns.md`](confluence-patterns.md) | Space lookup, ID and title conventions, and the EXP / CXR / PLAN / SIG page structures. |
| [`miro-agent.md`](miro-agent.md) | EXP-only Miro document template and call sequence. |
| `README.md` | This overview and installation notes. |

---

## Configuration (replace for your organisation)

The Markdown sources contain **MYOB-internal defaults** for the AC1 Confluence space so the skill works out of the box for that environment. **If you fork this skill**, replace these with your Cloud ID, space key and parent page IDs.

| Setting | Value in this repo | Used in |
|---------|-------------------|---------|
| **Cloud ID** | `4fdd78ef-1f86-405c-ab28-40469e369529` | `SKILL.md`, `confluence-patterns.md` |
| **Space key** | `AC1` | `confluence-patterns.md` |
| **Parent page, Experiments (EXP)** | `11423711674` | EXP pages |
| **Parent page, Research & Experimentation Workspace (CXR)** | `11380195572` | CXR pages |

To adapt the skill:

1. Search-and-replace the cloud ID and space key across the Markdown files.
2. Update parent IDs to match your folder hierarchy.
3. Update any hardcoded Confluence URLs (for example in [`miro-agent.md`](miro-agent.md)) to your tenant hostname.

---

## Attribution

[`research-agent.md`](research-agent.md) is adapted from community methodology content (see file header for original source reference).
