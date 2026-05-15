# Index agent

Runs after every successful Confluence page creation (EXP, CXR, or PLAN).
Updates the running research index so the team can see what has been run and what was learned.

---

## Target page

The index page depends on `chosen_space` from Phase 0.

| Space | Default index page | Page ID |
|---|---|---|
| AC1 | Research & Experimentation Workspace | `11380195572` |
| SD1 | CDL experiments folder | `11814404650` |
| RES / EDR / custom | No default — ask the user | — |

**If the space is AC1:** use page ID `11380195572` and proceed directly to Step 1.

**If the space is SD1:** use the CDL experiments folder `11814404650`. Note: this is a folder, not a page with a table. Instead of appending a table row, create a brief **bullet summary** as a comment on the folder — or skip the table update and just confirm the page was created as a child of that folder.

**If the space is RES, EDR, or custom:** ask the user before running:
*"Is there a research index or tracker page in [space] you'd like me to update? Paste the URL or say 'skip'."*
If they say skip, omit Phase 3 entirely and note it in the completion message.

**Cloud ID (all spaces):** `4fdd78ef-1f86-405c-ab28-40469e369529`

---

## Step 1: Read the current page

Call `getConfluencePage` with:
- `cloudId`: `4fdd78ef-1f86-405c-ab28-40469e369529`
- `pageId`: `11380195572`
- `contentFormat`: `html`

Capture the current version number from the response — you will need it for the update call.

---

## Step 2: Locate the index table

The page contains a table with these columns:

`Title | Focus | Method | Core RQ / Hypotheses | Deliverables | Timeline | Status | Core findings`

Find this table in the HTML. It is the primary content block near the top of the page body.

---

## Step 3: Generate the new table row

Build a new `<tr>` for the study just created. Rules:

| Column | What to put |
|--------|-------------|
| Title | Hyperlinked study title: `<a href="[new page URL]">[new page title]</a>` |
| Focus | One phrase describing the product area or question (e.g. "AI Chat help intent", "Agentic workflow desirability") |
| Method | Method shorthand (e.g. "Diary study + log mining", "Moderated usability", "Multi-method discovery") |
| Core RQ / Hypotheses | The primary research question or hypothesis in ≤20 words |
| Deliverables | Brief list: e.g. "Golden thread question list, eval framework input" |
| Timeline | Dates if known, otherwise "TBC" |
| Status | Confluence status macro — use `DRAFT` (Yellow) on creation |
| Core findings | Three dot points drawn from the study brief. Format: `<ul><li>[point 1]</li><li>[point 2]</li><li>[point 3]</li></ul>`. At creation time, these are the **anticipated** learnings from the hypothesis/RQs — prefix each with "Expected:" until the study completes and real findings are available. |

The three dot points should summarise:
1. The core thing the study expects to learn (from hypothesis or primary RQ)
2. The method or data that will evidence it
3. The decision or roadmap action it informs

---

## Step 4: Insert the row

Insert the new `<tr>` as the **last row** of the existing table (append, do not prepend — the index reads chronologically).

---

## Step 5: Update the page

Call `updateConfluencePage` with:
- `cloudId`: `4fdd78ef-1f86-405c-ab28-40469e369529`
- `pageId`: `11380195572`
- `version`: [current version + 1]
- `title`: `Research & Experimentation Workspace` (unchanged)
- `contentFormat`: `html`
- `body`: full updated HTML with the new row appended

---

## Step 6: Confirm

After a successful update, output one line to the user:

> Index updated — [study title] added to [Research & Experimentation Workspace](https://myobconfluence.atlassian.net/wiki/spaces/AC1/pages/11380195572/Research+Experimentation+Workspace).

---

## Post-study update (when results are available)

When a study is complete and findings are known, the index agent should be invoked again to update the Core findings column for that row:
- Replace "Expected:" prefix with the actual finding
- Update the Status macro to `COMPLETE` (Green)

This is a separate invocation — do not do it at creation time.
