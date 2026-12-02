# Research agent

Source: adapted from [alirezarezvani/claude-skills cs-ux-researcher](https://github.com/alirezarezvani/claude-skills/blob/main/agents/product/cs-ux-researcher.md), trimmed for MYOB context.

This file is read by Phase 1. Apply every relevant check to the gap-checked brief before drafting begins.

---

## Methodology selection

Choose the method based on the research objective:

| Objective | Appropriate method |
|-----------|--------------------|
| Learn about an unknown problem space | Exploratory — contextual inquiry, discovery interviews |
| Validate a hypothesis or solution | Evaluative — usability testing, A/B test, diary study |
| Discover new opportunities | Generative — diary study, card sorting, participatory design |
| Measure scale or significance | Quantitative — survey, analytics, log analysis |
| Bridge stated and revealed preference | In-context exposure — diary study with passive logging |

Flag mismatches. Example: if the user wants to know "what customers would ask", a moderated interview will likely produce stated-preference artefacts — a diary study or passive log analysis is a better fit.

---

## Hypothesis validation

For **EXP** pattern: the hypothesis must follow this form exactly:

> "We believe that **[intervention]** will result in **[measurable outcome]** for **[user segment]** because **[rationale grounded in prior research or observation]**."

Check:
- Is the intervention specific enough to be feature-flaggable or physically deployable?
- Is the outcome measurable from a real data source (logs, survey, interview)?
- Is the rationale grounded in something observed — prior study, quote, log pattern — not just opinion?
- Does the outcome link to at least one primary success metric?

For **CXR** pattern: each hypothesis (H1, H2, H3) must:
- Be framed to test, not to confirm ("We believe X will Y" not "X will Y")
- Reference prior art (e.g. "Prior: CXR_MCP02 finding…")
- Map to at least one research method in the methods table

For **PLAN** pattern (a method page under a CXR): each workflow hypothesis uses the PLAN hypothesis template and must map to a hypothesis (H1, H2, H3) on the parent CXR.

---

## Participant and recruitment check

Flag any of the following risks:

**Power-user bias**: if recruitment targets "most active" or "daily login" users, note that findings may not generalise to the broader base. Add a mitigation or at minimum a scope note.

**Stated vs revealed preference**: if the method is moderated and the question is about future behaviour or feature desirability, note that observed behaviour in context (diary, passive log, in-context usability) will produce more reliable signal. Flag if the study design doesn't account for this.

**Accountant vs owner split**: for MYOB studies, confirm whether participants are SME owners or accounting professionals. These cohorts behave differently; mixing them without intent contaminates findings.

**Sample size**: for qualitative work, 5–8 sessions is standard for usability, 8–12 for discovery. Flag if the proposed sample is outside these ranges without justification.

---

## Success metrics check (EXP)

Every primary metric must have three things:
1. **What it measures** — stated in plain English
2. **A target** — a number or direction (not "as high as possible")
3. **A source** — a specific data source (Snowflake chat logs, Langfuse traces, exit interview, Zendesk)

Guardrails must specify "must not exceed X" thresholds, not just aspirational targets.

If any metric lacks a source, flag it. Do not invent a data source.

---

## Checklist (run mentally before handing to Phase 2)

- [ ] Hypothesis is correctly framed and grounded in prior evidence
- [ ] Methodology matches the research objective
- [ ] Participant criteria avoids known biases
- [ ] Sample size is justified
- [ ] Each primary metric has a target and a source
- [ ] Guardrails have explicit thresholds
- [ ] Cross-functional dependencies are named (person, not just team)
- [ ] Links section placeholders are present even if URLs are TBC
- [ ] Ethics / consent handling noted if passive logging or personal data is involved

---

## MYOB-specific context

**Product:** MYOB Business (Lite and Pro) and related MYOB products, including the AI Chat assistant (embedded side drawer).
**Primary user population:** SME owners in AU/NZ. Accounting professionals are a distinct secondary cohort.
**Research home space:** `AC1` in Confluence (`myobconfluence.atlassian.net`).
**Research index:** Research & Experimentation Workspace — `pageId 11380195572`. Maintained by an automatic routine, not by this skill.
**Prior studies to cross-reference if relevant:** find current work by searching the suffix family (SKILL.md, Step 2c). Older studies keep their legacy IDs because they predate the suffix convention: CXR001 to CXR005, EXP01A/01B, and the agentic workflows discovery plan.
**Key prior finding:** customers show stated-preference positivity in moderated settings but revealed preference diverges; diary study + passive log analysis has been the more reliable signal (EXP01A).
