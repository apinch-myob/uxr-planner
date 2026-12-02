# uxr-planner

An agent skill that plans UX research, publishes structured pages to **Atlassian Confluence**, and (for experiments) creates a **MYOB-branded Miro** summary slide. Pick the folder for the tool you use:

| Folder | For | Install |
|--------|-----|---------|
| [`claude/`](claude/) | Claude (claude.ai, Claude Code) | Copy the contents of `claude/` into your Claude skills folder as `uxr-planner/` |
| [`cursor/`](cursor/) | Cursor | Copy the contents of `cursor/` into `~/.cursor/skills/uxr-planner/` (see [`cursor/README.md`](cursor/README.md)) |

Both variants follow the same rules: four patterns (EXP, CXR, PLAN, SIG), the same phases, the same ID and title conventions, and connectors reached through Runlayer. The skill does not edit the research index. An automatic routine maintains it.

---

## How the two variants differ

| | `claude/` | `cursor/` |
|---|---|---|
| Layout | `SKILL.md` plus a `references/` subfolder | Flat: all files beside `SKILL.md` |
| Phase 0 questions | Asked in one plain-text message, then waits for a reply | Questions 1 and 3 through the AskQuestion tool, question 2 as plain text |
| `research-agent.md` | MYOB context line says "and related MYOB products, including the AI Chat assistant" | MYOB context line says "AI Chat assistant" only |
| Extra files | None | `README.md` (Cursor install notes), `index-agent.md` (see below) |

Everything else in `SKILL.md`, `confluence-patterns.md` and `miro-agent.md` is the same in both.

---

## Source of truth

Both folders mirror the copies in `MYOB-Technology/design-playground`:

- `claude/` mirrors `.claude/skills/uxr-planner/`
- `cursor/` mirrors `.cursor/skills/uxr-planner/`

Change them there first, then sync here, so the repos do not drift.

---

## Known leftovers

- `cursor/index-agent.md` is not used. The Cursor `SKILL.md` says the skill must not edit the index, and nothing reads this file. It is kept so this repo matches design-playground exactly. Remove it in both places together.
- `cursor/README.md` says the Claude version lives at `.claude/skills/uxr-planner/`. In this repo it is the `claude/` folder.

---

## Configuration (replace for your organisation)

The skill files contain **MYOB-internal defaults** for the AC1 Confluence space. If you fork this skill, replace these in both variants.

| Setting | Value in this repo |
|---------|-------------------|
| Cloud ID | `4fdd78ef-1f86-405c-ab28-40469e369529` |
| Space key | `AC1` |
| Parent page, Experiments (EXP) | `11423711674` |
| Parent page, Research & Experimentation Workspace (CXR) | `11380195572` |

---

## Attribution

`research-agent.md` is adapted from community methodology content (see the file header for the original source).
