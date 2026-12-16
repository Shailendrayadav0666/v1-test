---
name: ve-regression
description: >
  Regression check for ONE story, bug or enhancement whose code PR ([STORY], [BUG] or [ENH]) has
  merged into the Base Branch, whatever its tracker status (JIRA, ADO, GitHub or LOCAL). Runs on the
  Base Branch for every cycle type. Epic cycle: asks which story, offering the stories that already
  have a validation report, and reads the cycle's documents from the open epic branch (an archived
  epic: from its archive). Bug or enhancement cycle: the cycle's one ticket, its documents read from
  the archive that rode the merged [BUG]/[ENH] PR. Needs a validation report from /ve-validate first.
  Asks which earlier run to compare against (the latest validation or regression report, the
  baseline-regression.log captured before the item's code was written, or a named report), runs all
  unit and API contract tests, and the integration (if applicable), end-to-end (if applicable) and
  accessibility (if applicable) tests, and compares the results with that baseline: new failures
  (regressions), fixed tests, flaky tests and coverage changes, each Critical or High regression
  investigated with its probable cause, steps to reproduce and evidence. Writes
  regression-report-v<n>-<YYYY-MM-DD>.md into the item's test-plan folder, published through its own
  [TEST-REPORT] PR from the branch test/<TICKET-ID>-<title>, then tells the Verification Engineer how
  to finish. Needs no deployed environment. Never changes status, code, tests or the test plan.
when_to_use: >
  Trigger when the user says: "ve-regression", "/ve-regression 1.2", "/ve-regression PROJ-123",
  "regression for story 1.2", "regression for this bug", "run regression", "did anything else break",
  "compare with the last validation", "regression report", "qa regression".
allowed-tools: Read Grep Glob Edit Write Bash
---

# ve-regression: Check That Nothing Else Broke

The Verification Engineer runs this once a story has a validation report. It runs all unit and API
contract tests, and the integration (if applicable), end-to-end (if applicable) and accessibility (if
applicable) tests, on the code and compares the results with an earlier run. It reports only Critical
and High regressions.

The recommended order for one item is `/ve-validate` → `/ve-regression` → `/ve-execute` (optional) →
`ve-list-work` Option B. `/playwright-automate` is separate: it writes Playwright tests through its own
Automation PR.

**Where it runs, by cycle:**

| | Epic cycle | Bug or enhancement cycle |
|---|---|---|
| Run it on | the Base Branch | the Base Branch, after the `[BUG]`/`[ENH]` pull request merged into it — never the `bug/…` or `enhancement/…` branch |
| Story | one story with a validation report, asked in Step 2 | the cycle's one ticket |
| `<unit-key>` | `story-<N.M>` | `bug-<TICKET-ID>` or `enhancement-<TICKET-ID>` |
| `<docs>`: where `spec/`, `runtime-artifacts/` and `reports/` are read | open cycle: `git show origin/<epic-branch>:<path>`; archived epic: `aire-archives/epics/<EPIC-ID>-<slug>/` in the working tree | the cycle archive in the working tree, `aire-archives/<bugs\|enhancements>/<TICKET-ID>-<slug>/` (it rode the merged pull request: `archive-epic` runs on the cycle branch before it merges) |
| The code PR (the gate, Step 2) | the story's `[STORY]` PR | the ticket's `[BUG]` or `[ENH]` PR |
| The story's folder | `<Test Plan Folder><TICKET-ID>-<title>/`, on `origin/<base-branch>` (or the open `[TEST]` PR's branch, `common/branching-strategy.md` Section 7.3) and on the story's report branch `origin/test/<TICKET-ID>-<kebab-title>` (Step 2) | the Test Plan Folder, `test-plans/<TICKET-ID>-<title>/`, on `origin/<base-branch>` and on the ticket's report branch `origin/test/<TICKET-ID>-<kebab-title>` (Step 2) |
| The report and the audit entry go | the report into the story's `[TEST-REPORT]` pull request; the audit entry, open cycle only, to the story's own fragment `runtime-artifacts/stories/<unit-key>/audit.md` on the epic branch (an archived epic: none) | the report into the ticket's `[TEST-REPORT]` pull request; no audit entry (the cycle is archived, and the archive is never edited) |

The report is published through the story's own report pull request,
`aire-workflow/common/branching-strategy.md` Section 7.6, every cycle type the same way: the branch
`test/<TICKET-ID>-<kebab-title>` (the story's test-plan folder name; always this one branch, never
`-2`, `-3`) and the title `[TEST-REPORT][<TICKET-ID>] Test reports — <story or ticket title>`.

**Boundaries:**
- Runs only on the Base Branch, and never switches it.
- Never runs anything against DEV or any other deployed environment.
- Writes only its report (into the story's folder) and, on an open epic cycle, one audit entry. It
  links the story to the `[TEST-REPORT]` pull request it raises or updates. Never edits code, tests,
  the test plan, the Story Tracker or any status, and never raises a bug.
- Never reads or checks the tracker status as a gate: the gate is the code PR's merge (Step 2).

---

## Step 1: Preconditions and the Cycle

1. **Clean tree, current branch.** `git fetch origin`, then `git branch --show-current`:
   - **`bug/…`, `enhancement/…`, `epic/…`, `story/…`, `test/…` or `automation/…`**: stop, nothing
     written: `Run /ve-regression on the Base Branch (the branch the cycle's code PRs merge into) — not on <branch>.`
   - `git status --porcelain` must print nothing. Otherwise stop:
     `Commit or stash your changes on <branch>, then run /ve-regression again.`
   - `git pull --ff-only`.
2. **Find the cycle.** Open epic cycles come first, then the archives on this branch:
   - **Open epic cycle** — an `origin/epic/*` branch holding `runtime-artifacts/aire-state.md`:
     ```bash
     git for-each-ref --format='%(refname:short)' refs/remotes/origin/epic/
     git cat-file -e <ref>:runtime-artifacts/aire-state.md          # succeeds = the cycle is open
     git grep -l "<story or Tracker ID>" <open refs> -- runtime-artifacts/   # when the request names one
     ```
     One open cycle (holding the named item, when one is named), use it: `<docs>` is
     `git show origin/<epic-branch>:<path>`, the story fragments listed with
     `git ls-tree -r --name-only origin/<epic-branch> -- runtime-artifacts/stories/`. Several and none
     named, ask which, listing each branch.
   - **Bug or enhancement ticket** — the request names a Tracker ID, no open epic cycle holds it, and
     the working tree holds its cycle archive `aire-archives/bugs/<TICKET-ID>-*/` or
     `aire-archives/enhancements/<TICKET-ID>-*/` (several: the newest by the `**Archived**:` line of
     its `archive-manifest.md`). That archive is `<docs>`.
   - **Archived epic** — the request names a story or Tracker ID that no open cycle holds, and
     `git grep -l "<ID>" -- 'aire-archives/epics/*/runtime-artifacts/'` finds it in an archive
     `aire-archives/epics/<EPIC-ID>-<slug>/`. That archive is `<docs>`.
   - **Nothing found** → stop, nothing written:
     `No open cycle or cycle archive holds <ID> on <branch>. Run /ve-regression on the Base Branch once the item's code PR has merged into it.`
     (No ID named and no open epic cycle: `No open epic cycle on origin. Name the item: /ve-regression <N.M | TICKET-ID>.`)
3. Read `## Tracker` (`Type`: JIRA | ADO | GITHUB | LOCAL, `Project Key / Repo / Org`, `Epic URL`),
   `## Branching` (Base Branch, Test Plan Folder; a bug or enhancement cycle also its `Bug Branch` /
   `Enhancement Branch` and `Bug PR` / `Enhancement PR`) and the `## Story Tracker` from
   `runtime-artifacts/aire-state.md` in `<docs>`, with the `runtime-artifacts/stories/*/state.md`
   fragments — the resolved view of `aire-workflow/common/parallel-work-state.md` Section 4.
4. **Branch check:** `git branch --show-current` must print the Base Branch. Otherwise stop:
   `Run /ve-regression on <base-branch>: git switch <base-branch>`.
5. **Tracker sign-in check**, by `Type` (`aire-workflow/common/tracker-sync.md` Section 1):
   - **JIRA**: the Atlassian MCP answers (`getAccessibleAtlassianResources`). Otherwise stop:
     `The Atlassian MCP is not connected. Connect it, then run /ve-regression again.`
   - **ADO**: run
     ```bash
     az devops project list --organization "<org-url>" --top 1 --query "value[].name" -o tsv
     ```
     `<org-url>` is the organization in `Project Key / Repo / Org` under `## Tracker` read from
     `<docs>` (item 3) — never a hardcoded organization. Exit 0 → signed in, however the user signed
     in: `az devops login` with a PAT, `az login`, or `AZURE_DEVOPS_EXT_PAT`. Never use
     `az account show` — it is empty after a PAT sign-in. `az devops` not recognized →
     `az extension add --name azure-devops`, then run the check again. Any other failure → stop:
     `Not signed in to Azure DevOps for <org-url>. Run: az devops login --organization <org-url> and paste a PAT (Work Items: Read & write), then run /ve-regression again.`
   - **GITHUB**: covered by item 6.
   - **LOCAL**: nothing to check.
6. The repository host is GitHub: `gh auth status` must succeed. Otherwise stop: `Run gh auth login first.`

---

## Step 2: The Story and Its Reports

1. **Find the story's report branch.** A story's reports are published from its own branch
   `test/<TICKET-ID>-<kebab-title>`, where `<TICKET-ID>-<kebab-title>` is the name of the story's
   folder (`aire-workflow/common/branching-strategy.md` Section 7.6). List the report branches on
   origin: `git for-each-ref --format='%(refname:short)' 'refs/remotes/origin/test/'`.
2. **Find the reports.** The reports are the `validation-report-v*` and `regression-report-v*` files
   in the story's folder (epic: the folder starting `<TICKET-ID>-` in `<Test Plan Folder>`, for every
   story in the Story Tracker; bug or enhancement: the Test Plan Folder itself), on
   `origin/<base-branch>` and, when the story's report branch exists, on it:
   `git ls-tree -r --name-only origin/test/<TICKET-ID>-<kebab-title> -- <story folder>`. A report on
   the branch only is read with `git show origin/test/<TICKET-ID>-<kebab-title>:<file>`.
3. **Epic cycle — ask which story**, offering only stories that have at least one validation report.
   Skip the question when the request names a story. **Bug or enhancement cycle**: the story is the
   cycle's one ticket; ask nothing.
   ```markdown
    Which story do you want to check for regressions?

      A) 1.2 (PROJ-101) <title>   latest validation report: validation-report-v1-2026-11-20.md
      B) 2.3 (PROJ-107) <title>   latest validation report: validation-report-v2-2026-11-21.md
      X) Other (please describe after [Answer]: tag below)

   [Answer]:
   ```
4. **The code PR gate — merged into the Base Branch, whatever the tracker status.** The code PR is
   the `PR` of the item's row in the resolved Story Tracker (item 3 of Step 1): an epic story's
   `[STORY]` PR, a bug's `[BUG]` PR, an enhancement's `[ENH]` PR (a bug or enhancement cycle also
   records it as `Bug PR` / `Enhancement PR` under `## Branching`). A cell that says `pending` is
   resolved live from the item's branch
   (`gh pr list --head <branch> --state all --json number,url,state,mergedAt,baseRefName`,
   `aire-workflow/common/parallel-work-state.md` Section 4 item 6). Read its state live:
   ```bash
   gh pr view <PR> --json state,baseRefName,mergeCommit,url
   ```
   Never read the row's `Merged` column or the tracker status for this gate. Refuse, nothing written:
   - no PR recorded or found → `<Story N.M | TICKET-ID> has no code PR recorded. Run /ve-regression once its code PR has merged into <base-branch>.`
   - `OPEN` or `CLOSED` → `The code PR for <Story N.M | TICKET-ID> is <OPEN | CLOSED> (<PR URL>). Run /ve-regression once it has merged.`
   - `MERGED` into another branch → `The code PR for <Story N.M | TICKET-ID> merged into <baseRefName>, not <base-branch> (<PR URL>). Run /ve-regression once the code reaches <base-branch>.`

**No validation report for the story** (or none in the cycle), stop:
```markdown
 No validation report found for <Story N.M | TICKET-ID>.
 Run /ve-validate <N.M | TICKET-ID> first.
```

---

## Step 3: Choose the Baseline

```markdown
 Which earlier run should I compare against?

   A) latest: <newest validation or regression report in the story's folder>, run on <short sha>
   B) story baseline: the whole repo test suite run captured on the freshly cut branch, before the
      code of <Story N.M | TICKET-ID> was written, at <short sha>
   C) report <filename>: a specific validation or regression report from <Test Plan Folder>
   X) Other (please describe after [Answer]: tag below)

[Answer]:
```

Mark one option `(recommended)`: **A** when the newest report ran on an older commit than `HEAD`
is now; otherwise **B**.

| Choice | Baseline results | Baseline commit |
|---|---|---|
| A or C | the report's Test Execution Summary, failing-test list and coverage | its `Code under test` line |
| B | `reports/unit-test-evidence/<unit-key>/baseline-regression.log` in `<docs>` (written by `dev-implement` Step 1.5 item 4.5, `bug-fix-implement` and `enhancement-implement`; `aire-workflow/common/work-unit-artifacts.md` E1) | the base SHA in that folder's `evidence-manifest.md` (`Branch / head`: `<branch> @ <short sha> · base <short sha>`) |

With B, show coverage changes as N/A (the log carries no coverage), and compare only the tests the
log lists; list the other results (integration, end-to-end and accessibility, when the log does not
hold them) without a comparison. A log that records the repo had no test suite gives every test now
the "did not exist" row of Step 6. No `baseline-regression.log` in `<docs>` → B is not offered.

---

## Step 4: Set Up the Comparison

1. Note the baseline's totals: passed, failed, skipped, coverage, and its list of failing tests.
2. Record the commit under test: `git rev-parse --short HEAD`.
3. Install the project's dependencies from its lockfile only (for example `npm ci`,
   `pip install -r requirements.txt`, `mvn -q dependency:resolve`, `dotnet restore`). Never add or
   upgrade a package. An install that fails ends the run: record the error in the report.
4. **Test commands.**
   - **Unit and API contract**: the exact commands, working directories and coverage flags from
     `reports/unit-test-evidence/<unit-key>/evidence-manifest.md` and
     `reports/api-contract-test-evidence/<unit-key>/evidence-manifest.md` in `<docs>`
     (`Commands run`). A manifest missing, use the project's standard unit or API test command for its
     stack and record that in the report.
5. **What changed since the baseline**:
   - `git log --oneline <baseline-sha>..HEAD`: the commits, and the stories they belong to (from
     the `[STORY]`, `[BUG]` and `[ENH]` PR titles in the merge commits and the Story Tracker `PR`
     column);
   - `git diff --name-only --diff-filter=A <baseline-sha>..HEAD -- tests/`: tests added since.

---

## Step 5: Run All the Tests

Run every test of each kind, not only the story's, and keep the full output of each run:

1. **Unit tests** (`tests/unit/`), with coverage. Record the overall line coverage and the coverage
   per top-level module of the code.
2. **API contract tests** (`tests/api/`).
3. **Integration tests** (if applicable).
4. **End-to-end tests** (if applicable; `tests/e2e/`, written by `/playwright-automate`).
5. **Accessibility tests** (if applicable).

When a test needs the application running, start it locally with the project's own start command
and stop it after. Never point a test at DEV or any other deployed environment. Never assume a
result. A test run that does not start is a failure with its error.

---

## Step 6: Compare and Investigate

**Compare test by test with the baseline:**

| Result now | At baseline | It is |
|---|---|---|
| fails | passed | a **new failure**, a candidate regression |
| fails | did not exist | a **new test failing**: not a regression, investigated the same way |
| passes | failed | **fixed** |
| fails | failed | already failing: listed, not counted as a regression |

**Flaky tests:** re-run each failing test twice more on its own. One that passes on any re-run is
flaky, not a regression; record its pass rate (for example 2 of 3).

**Coverage:** overall, and per top-level module of the code, now versus the baseline. A drop is
listed with the module.

**For each new failure:**
- **Regression or expected change.** An expected change is a test whose behaviour a later merged
  story changed on purpose (its requirement or acceptance criterion changed); name that story. All
  others are regressions.
- **Probable cause:** the commits since the baseline that touched the code the test covers
  (`git log --oneline <baseline-sha>..HEAD -- <files>`), and the story each belongs to.
- **Severity**: Critical (a core behaviour is broken, data loss, a security finding) or High (a
  feature no longer works as its acceptance criteria say). Only Critical and High regressions are
  reported, numbered `REG-<nn>`, with steps to reproduce (the command, working directory, commit and
  failing test), expected result, actual result and evidence (the relevant lines of the test output),
  and the five fields `/raise-defect` asks for prepared so the Verification Engineer can log it as is:
  **Title**, **Description** (the steps to reproduce, expected and actual result), **Severity**
  (`Critical` or `High`), **Environment Found** (`Local — <branch> at <short sha>`) and **Discovery
  Activity** (`Regression testing (/ve-regression)`).

**Overall status:** NO REGRESSIONS, or REGRESSIONS FOUND (any Critical or High regression).

---

## Step 7: Write the Regression Report

1. **Where to write it** — every cycle type the same way: the story's report branch
   `test/<TICKET-ID>-<kebab-title>`, opened in the `.aire-test-plans/` worktree exactly as
   `aire-workflow/common/branching-strategy.md` Section 7.6 items 1 and 2 say:
   ```bash
   git fetch origin --prune
   grep -qxF '.aire-test-plans/' .git/info/exclude || echo '.aire-test-plans/' >> .git/info/exclude
   # the branch is not on origin (never created, or deleted after its PR merged): create it
   git worktree add -b test/<TICKET-ID>-<kebab-title> .aire-test-plans origin/<base-branch>
   # the branch is on origin: reuse it
   git worktree add .aire-test-plans test/<TICKET-ID>-<kebab-title> && git -C .aire-test-plans pull --ff-only
   # ...and when it has no open PR, bring it up to date with the Base Branch
   git -C .aire-test-plans merge --no-ff origin/<base-branch>
   ```
   Write in `.aire-test-plans/<story folder>`. Never rebase or force-push the branch. A merge
   conflict → `git -C .aire-test-plans merge --abort`, stop and report it. `.aire-test-plans/` already
   present → another terminal may be using it: never force-remove it; ask the Verification Engineer to
   close it first.
2. **File**: `regression-report-v<n>-<YYYY-MM-DD>.md` in the story's folder, where `<n>` is one
   higher than the highest `regression-report-v*` in that folder on `origin/test/<TICKET-ID>-<kebab-title>`
   (when it exists) or on `origin/<base-branch>` (1 when none). Never overwrite an earlier report.
   Write only the report: never edit a test-plan file.

```markdown
# Regression Report: <Story N.M | Bug | Enhancement> (<TICKET-ID>) <title>

**Date**: <YYYY-MM-DD>
**Checked by**: <session email>, with /ve-regression
**Code under test**: <branch> at <short sha>
**Baseline**: <report file, or "story baseline"> at <short sha>
**AIRE version**: <N, read live from CLAUDE.md>

## Summary

**Overall status**: NO REGRESSIONS | REGRESSIONS FOUND

New failures: <X>. Fixed: <Y>. Flaky: <Z>.

## What Changed Since the Baseline

<commits and the stories they belong to; tests added>

## Test Comparison

| Category | Baseline | Now | Change |
|----------|----------|-----|--------|
| Total tests | | | |
| Passed | | | |
| Failed | | | |
| Skipped | | | |
| Coverage | | | |

## New Failures

| ID | Test | Kind | Baseline | Now | Regression or expected change | Severity |
|----|------|------|----------|-----|-------------------------------|----------|

## Regression Details

### REG-01: <test name>
**Severity**: <Critical | High>
**Probable cause**: <analysis>
**Related changes**: <commits and stories>
**Steps to reproduce**: <command, working directory, commit, test>
**Expected result**: <from the test>
**Actual result**: <from the output>
**Evidence**: <output lines>
**For /raise-defect**: Title: <title> · Severity: <Critical | High> · Environment Found: Local — <branch> at <short sha> · Discovery Activity: Regression testing (/ve-regression)

## Fixed Tests

| Test | Baseline | Now | Notes |
|------|----------|-----|-------|

## Flaky Tests

| Test | Pass rate | Recommendation |
|------|-----------|----------------|

## Coverage Changes

<overall change; modules that went up; modules that went down>

## Recommendations

<the regressions that must be fixed before the story is approved, flaky tests to look at>

## Evidence

<the summary lines and the failure output of each run>
```

---

## Step 8: Publish, Log and Close

The audit entry — open epic cycle only, appended at the end of the story's own fragment
`runtime-artifacts/stories/<unit-key>/audit.md` on the epic branch
(`aire-workflow/common/parallel-work-state.md` Section 3.1; never the shared
`runtime-artifacts/audit.md`). A bug or enhancement cycle, or an archived epic, writes no audit entry:
the cycle is archived, and the archive is never edited. The entry follows
`aire-workflow/common/audit-logging.md` (Section 5 base format plus the Section 5.1 fields; the
timestamp from one real clock command, `date -u +%Y-%m-%dT%H:%M:%SZ`):

```markdown
## Verification Engineer Regression (ve-regression)
**Timestamp**: <ISO 8601, real clock>
**User Email**: <session email, read live>
**User Input**: "<complete raw input>"
**AI Response**: "Regression check run and report published"
**TRACKER ITEM**: "<full tracker hyperlink, or the local Story ID>"
**Epic Link**: "<Epic URL from ## Tracker, or none>"
**Unit**: "<unit-key>"
**Code under test**: "<branch> at <short sha>"
**Baseline**: "<report file | story baseline> at <short sha>"
**Result**: "<overall status>, <X> new failures, <Y> fixed, <Z> flaky"
**Report**: "<report path>, [TEST-REPORT] PR <URL> (updated | raised)"
**AIRE VERSION**: "<N, read live from CLAUDE.md>"
**Context**: ve-regression skill

---
```

1. **Publish and log.** Ask nothing. Every cycle type publishes the report the same way
   (`aire-workflow/common/branching-strategy.md` Section 7.6 items 4 to 6):
   ```bash
   git -C .aire-test-plans add <story folder>
   git -C .aire-test-plans diff --name-only --cached | grep -v '^<story folder>'   # must print nothing
   git -C .aire-test-plans commit -m "Regression report for <Story N.M | Bug | Enhancement> (<TICKET-ID>)" -m "AIRE-Version: <N>"
   git -C .aire-test-plans push -u origin test/<TICKET-ID>-<kebab-title>
   # push rejected: git -C .aire-test-plans pull --no-rebase, then push once more
   git worktree remove .aire-test-plans
   ```
   - **Open `[TEST-REPORT]` PR** (`gh pr list --head test/<TICKET-ID>-<kebab-title> --state open --json number,url`):
     the push updated it. Add one line to its body naming the report and its result
     (`gh pr edit <n> --body-file <file>`).
   - **None open**: raise it into the Base Branch with the title
     `[TEST-REPORT][<TICKET-ID>] Test reports — <story or ticket title>`, the labels `ai-generated` and
     `aire-v<N>`, and a body naming each report with its result, carrying the tracker line below and
     ending with `AIRE Framework: v<N>`:
     `gh pr create --base <base-branch> --head test/<TICKET-ID>-<kebab-title> --title "<title>" --body-file <file> --label "ai-generated" --label "aire-v<N>"`
     (create a missing label first with `gh label create`, and read the labels back with `gh pr view`).
   - **Link the story to the pull request** — every cycle type, whether the PR was raised or updated
     by this run: the item is the story's Tracker ID (epic, including an `epic-bugfix` bugfix story)
     or the ticket's ID (bug, enhancement), linked per `aire-workflow/common/tracker-sync.md`
     Section 9.2, by `Type`. Read first, write only what is missing, then read back:

     | Type | In the PR body (a new PR's body, or added to an existing PR's body when missing) | On the item |
     |---|---|---|
     | JIRA | `Tracker: <KEY>` | `getJiraIssueRemoteIssueLinks`: no link to the PR URL → a comment (`tracker-sync.md` Section 10) `Test reports: <PR URL>` |
     | ADO | `AB#<ID>` | `az boards work-item show --id <ID> --expand relations`: no Hyperlink to the PR URL → `az boards work-item relation add --id <ID> --relation-type "Hyperlink" --target-url "<PR URL>"` |
     | GITHUB | `Refs #<N>` | nothing more: the reference is the link |
     | LOCAL | `Story: <Story ID>` | nothing: no external object |

     Still missing after one retry → a non-blocking warning, shown in the closing block. Never remove
     a link someone else added.
   - **Open epic cycle only — log on the epic branch**, through the docs worktree
     (`aire-workflow/common/branching-strategy.md` Section 4):
     ```bash
     grep -qxF '.aire-docs/' .git/info/exclude || echo '.aire-docs/' >> .git/info/exclude
     git worktree add .aire-docs <epic-branch>
     # append the audit entry to .aire-docs/runtime-artifacts/stories/<unit-key>/audit.md
     # (a missing fragment starts with the parallel-work-state.md Section 3.1 header, Workflow: ve-regression)
     git -C .aire-docs add runtime-artifacts/stories/<unit-key>/audit.md
     git -C .aire-docs diff --name-only --cached | grep -v '^runtime-artifacts/stories/<unit-key>/audit.md$'   # must print nothing
     git -C .aire-docs commit -m "Audit: ve-regression Story <N.M>" -m "AIRE-Version: <N>"
     git -C .aire-docs pull --rebase && git -C .aire-docs push origin <epic-branch>
     git worktree remove .aire-docs
     ```
     `.aire-docs/` already present → another terminal may be using it: never force-remove it. Leave
     the entry unwritten, show it in the session output, and ask the Verification Engineer to close
     that worktree and append it; say so in the closing block.
2. **Clean the working tree.** The tree was clean at Step 1, so every path `git status --porcelain`
   now lists as untracked was created by this run: delete them. Never touch a tracked file.
3. **Print only this block:**

   ```markdown
   # Regression complete: <Story N.M | Bug | Enhancement> (<TICKET-ID>)

   **Report**: <report path>, in the [TEST-REPORT] pull request <URL>
   **Linked to the pull request**: <Tracker ID> <linked | NOT linked — <reason>; add the link by hand>
   **Result**: <overall status>. <X> new failures, <Y> fixed, <Z> flaky.

   **What to do next:**
      0.  Optionally run /ve-execute <N.M | TICKET-ID> to execute the manual test steps in the browser.
      1.  Read the validation and regression reports and decide:
          - If you found an issue: reject the story with ve-list-work Option B (`<N.M | TICKET-ID> reject`)
            and log the bug with /raise-defect, linked to <Story N.M | TICKET-ID>, using the fields
            prepared under each REG-<nn> in the report.
          - No issue found: approve the story with ve-list-work Option B (`<N.M | TICKET-ID> approve`): it
            moves to Ready for Testing.
      2.  Review the [TEST-REPORT] pull request <URL>, which now carries the story's
          validation and regression reports, and merge it.
   ```

   On an archived epic, bug or enhancement, `ve-list-work` has no role (it signs off only open cycles;
   a bug or enhancement is signed off on its cycle branch before its `[BUG]`/`[ENH]` PR merges). Item 1
   then reads: `Read the validation and regression reports. The cycle is archived, so the reports are
   the record; log any regression you confirm with /raise-defect, linked to <TICKET-ID>, using the
   fields prepared under each REG-<nn>.`

Say nothing after it.

---

## Critical Rules

- **A validation report comes first.** No `validation-report-v*` for the story, stop and point to
  `/ve-validate`.
- **The gate is the code PR, never the tracker status.** The item's `[STORY]`, `[BUG]` or `[ENH]` PR
  must have merged into the Base Branch, read live with `gh pr view`; no PR, an open or closed PR, or
  a PR merged into another branch → refused, naming it.
- **Always confirm the story and the baseline** before running anything.
- **Run all the tests** (unit, API contract, and integration (if applicable), end-to-end (if
  applicable) and accessibility (if applicable)) every time and never assume a result.
- **Every new failure is classified** as a regression or an expected change, with its evidence.
  Only Critical and High regressions are reported, each with the five `/raise-defect` fields prepared.
  The skill never raises a bug itself.
- **Run only on the Base Branch** for every cycle type (never the `epic/…`, `bug/…` or
  `enhancement/…` branch), with a clean working tree, and never switch it.
- **The report always goes through the story's own `[TEST-REPORT]` pull request**, from the branch
  `test/<TICKET-ID>-<kebab-title>` (`common/branching-strategy.md` Section 7.6) — never the cycle's
  `[TEST]` pull request or the `[BUG]`/`[ENH]` pull request. Labels `ai-generated` and `aire-v[N]`,
  body ending `AIRE Framework: v[N]`, commit trailer `AIRE-Version: [N]`, `[N]` read live from
  `CLAUDE.md`.
- **Link the story to that pull request** (`common/tracker-sync.md` Section 9.2) on every run — the
  epic story, the bug or the enhancement — whether the pull request was raised or updated.
- **Audit only on an open epic cycle**, in the story's own fragment
  `runtime-artifacts/stories/<unit-key>/audit.md`; a bug, enhancement or archived epic run writes no
  audit entry, because the archive is never edited. Never force-remove a worktree.
- **Never run anything against a deployed environment**, and never change status, code, tests or
  the test plan.
- **Never overwrite an earlier report.**
