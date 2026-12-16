---
name: ve-validate
description: >
  Validates ONE story, bug or enhancement against its code, once the item's own code PR ([STORY], [BUG]
  or [ENH]) has merged into the Base Branch, whatever its tracker status (JIRA, ADO, GitHub or LOCAL,
  read live). Runs on the Base Branch for every cycle type. Epic cycle: asks which merged story,
  reading the cycle's documents from the open epic branch, or from its archive when the epic is
  archived. Bug or enhancement cycle: the cycle's one ticket, reading the documents from its archive
  aire-archives/bugs|enhancements/<ID>-<slug>/ (it rode the merged PR). Pulls the branch, reads every
  test case of the item's test plan and crawls the code to check it is built the way each case says
  (Matches, Differs or Missing), runs the unit and API contract tests with coverage and the
  integration (if applicable), end-to-end (if applicable) and accessibility (if applicable) tests,
  traces every acceptance criterion and requirement to a passing test, checks the quality gates (unit
  coverage of the item's changed lines at or above unitTestCoverageMin, default 90 percent, the API
  contract, integration, end-to-end and accessibility tests passing, no open Critical or High bug linked
  to the item, security scan clean), and writes validation-report-v<n>-<YYYY-MM-DD>.md into the item's
  test-plan folder (test-plans/<cycle>/<TICKET-ID>-<title>/ on an epic, test-plans/<TICKET-ID>-<title>/
  on a bug or enhancement), published through the item's own [TEST-REPORT] PR from the branch
  test/<TICKET-ID>-<title>. Needs no deployed environment. Checks only the item's own code and reports
  only Critical and High findings. Never changes story or bug status, never edits code, tests or the
  test plan, and never raises a bug.
when_to_use: >
  Trigger when the user says: "ve-validate", "/ve-validate 1.2", "/ve-validate PROJ-123",
  "validate story 1.2", "validate this story", "validate this bug", "validate this enhancement",
  "run the tests for story 1.2", "check the story's code", "validation report for PROJ-123",
  "qa validate".
allowed-tools: Read Grep Glob Edit Write Bash
---

# ve-validate: Validate One Story Against Its Code

The Verification Engineer runs this. It checks two things:
- **The code against the test plan**: every test case of the item's test plan is checked against
  the code.
- **The tests and the quality gates**: the unit and API contract tests, and the integration (if applicable),
  end-to-end (if applicable) and accessibility (if applicable) tests, pass and the quality gates are met.

It checks only the item's own code (the story scope, Step 3 item 4) and reports only Critical and
High findings in it. "Story" below means the item being validated: an epic story, a bug or an
enhancement.

**The gate — the code PR has merged.** The skill validates an item only when its own code PR (an epic
story's `[STORY]` PR, a bug's `[BUG]` PR, an enhancement's `[ENH]` PR) has **merged into the Base
Branch**, whatever its tracker status — the same gate as `/playwright-automate`
(`aire-workflow/extensions/testing/playwright-automation/playwright-automation.md` PW-02). The tracker
status is never read or checked for the gate; it is only shown in the story list. Bugs are in scope.

**Where it runs, by cycle:**

| | Epic cycle (open) | Epic cycle (archived) | Bug or enhancement cycle |
|---|---|---|---|
| Run it on | the Base Branch | the Base Branch | the Base Branch, after the `[BUG]`/`[ENH]` PR merged — never the `bug/…` or `enhancement/…` branch |
| Story | one story whose `[STORY]` PR merged into the Base Branch | the same | the cycle's one ticket, its `[BUG]`/`[ENH]` PR merged into the Base Branch |
| `<unit-key>` | `story-<N.M>` | `story-<N.M>` | `bug-<TICKET-ID>` or `enhancement-<TICKET-ID>` |
| `<docs>`: where `spec/`, `runtime-artifacts/`, `reports/` and `tests/.evals/` are read | `git show origin/<epic-branch>:<path>` | the archive in the working tree, `aire-archives/epics/<EPIC-ID>-<slug>/` | the archive in the working tree, `aire-archives/<bugs\|enhancements>/<ID>-<slug>/` (`archive-epic` ran on the cycle branch, so the archive rode the merged PR) |
| The story's test plan | `<Test Plan Folder><TICKET-ID>-<title>/` from the open `[TEST]` PR's branch when it changes the story's folder, otherwise from `origin/<base-branch>` (Step 3) | the same folder, from `origin/<base-branch>` | the Test Plan Folder itself, `test-plans/<TICKET-ID>-<title>/`, from `origin/<base-branch>` |
| The report and the audit entry go | the report into the story's `[TEST-REPORT]` PR; the audit entry to the story's own fragment `runtime-artifacts/stories/<unit-key>/audit.md` on the epic branch, through `.aire-docs/` | the report into the story's `[TEST-REPORT]` PR; no audit entry (the archive is never edited) | the report into the ticket's `[TEST-REPORT]` PR; no audit entry (the archive is never edited) |

Unit keys are those of `aire-workflow/common/parallel-work-state.md` Section 2.1. Test plans are read
per `aire-workflow/common/branching-strategy.md` Section 7.3, laid out per Section 7.1, and written in
the format of `aire-workflow/implementation/test-plan.md` (the `TC-<PLAN>-<nn>` blocks and the
`## System Under Test` block, which targets the LOCAL instance).

The report is published through the story's own report pull request,
`aire-workflow/common/branching-strategy.md` Section 7.6, every cycle type the same way: the branch
`test/<TICKET-ID>-<kebab-title>` (the story's test-plan folder name; always this one branch, never
`-2`, `-3`) and the title `[TEST-REPORT][<TICKET-ID>] Test reports — <story or ticket title>`.

**What it reads:**

| What | Where |
|---|---|
| The story, its acceptance criteria and requirement IDs | `spec/plans/stories.md` and `spec/plans/requirements.md` in `<docs>` |
| The tracker type, the Base Branch, the Test Plan Folder | `## Tracker` (`Type`, `Project Key / Repo / Org`) and `## Branching` of `runtime-artifacts/aire-state.md` in `<docs>` |
| The story's code PR | the `PR` column of its row in the resolved Story Tracker (the shared table plus the `runtime-artifacts/stories/*/state.md` fragments, `common/parallel-work-state.md` Section 4), its state read live with `gh pr view` |
| Live tracker status (shown only) and the bugs linked to the story | the configured tracker, per `aire-workflow/common/tracker-sync.md` Sections 8 and 9.3 |
| The test commands | unit and API contract: `reports/unit-test-evidence/<unit-key>/evidence-manifest.md` and `reports/api-contract-test-evidence/<unit-key>/evidence-manifest.md` in `<docs>` (`Commands run`, `aire-workflow/common/work-unit-artifacts.md` Section 2); integration (if applicable), end-to-end (if applicable) and accessibility (if applicable): the project's package manifest or build file (Step 3) |
| The unit coverage target | `thresholds.unitTestCoverageMin` in `tests/.evals/config.json` (from `<docs>`, else the working tree; 90 when neither has it) |
| The code and the tests | the working tree, after a pull |

**Boundaries:**
- Runs only on the Base Branch, and never switches it.
- Never runs anything against DEV or any other deployed environment.
- Writes only its report (into the story's test-plan folder) and, on an open epic cycle, one audit
  entry in the story's own fragment. It links the story to the `[TEST-REPORT]` pull request it raises
  or updates. Never edits code, tests, the test plan, the Story Tracker or any status, and never
  raises a bug.

---

## Step 1: Preconditions and the Cycle

1. **Branch and tree.** `git fetch origin --prune`, then `git branch --show-current`:
   - **A cycle, story, test-plan, report or automation branch** (`epic/…`, `bug/…`, `enhancement/…`,
     `story/…`, `ve/…`, `test-plans/…`, `test/…`, `automation/…`): stop, nothing written:
     `Run /ve-validate on the Base Branch, after the item's code pull request has merged — not on <branch>.`
   - `git status --porcelain` must print nothing. Otherwise stop:
     `Commit or stash your changes on <branch>, then run /ve-validate again.`
   - `git pull --ff-only`.
2. **Find the cycle.**
   - **An open epic cycle on origin** (`aire-workflow/common/branching-strategy.md` Section 4 item 5):
     ```bash
     git for-each-ref --format='%(refname:short)' refs/remotes/origin/epic/
     git cat-file -e <ref>:runtime-artifacts/aire-state.md          # succeeds = the cycle is open
     git grep -l "<story or Tracker ID>" <open refs> -- runtime-artifacts/   # when the request names one
     ```
     The request names a story held by one open cycle, use it. None named: one open cycle, use it;
     several, ask which, listing each branch with its Parent Epic. `<docs>` = `origin/<epic-branch>`.
   - **An open bug or enhancement cycle holds the named ID** (the same check on
     `refs/remotes/origin/bug/` and `refs/remotes/origin/enhancement/`): its PR has not merged yet,
     stop: `The code pull request for <ID> has not merged into the Base Branch yet. Run /ve-validate once it has merged.`
   - **An archived cycle holds the named ID**, in the working tree:
     `aire-archives/bugs/<ID>-*/` or `aire-archives/enhancements/<ID>-*/` (a bug or enhancement), or an
     `aire-archives/epics/*/` whose `runtime-artifacts/` names the story
     (`git grep -l "<ID>" HEAD -- 'aire-archives/epics/*/runtime-artifacts/'`, an archived epic).
     Several matches: the newest by the `**Archived**:` line of its `archive-manifest.md`. That
     archive is `<docs>`.
   - **Nothing found.** A named ID with no open cycle and no archive here → stop:
     `No open cycle and no cycle archive for <ID> on <branch>. Run /ve-validate on the Base Branch its code pull request merged into, once it has merged.`
     No ID named and no open epic cycle → stop:
     `No open epic cycle on origin. Name the story or ticket: /ve-validate <N.M | TICKET-ID>.`
3. Read `## Tracker` (`Type`, `Parent Epic`, `Epic URL`, `Project Key / Repo / Org`, `Workflow Type`)
   and `## Branching` (Base Branch, Test Plan Folder, and on a bug or enhancement cycle the Bug or
   Enhancement Branch and Bug or Enhancement PR) from `runtime-artifacts/aire-state.md` in `<docs>`.
4. **Branch check.** `git branch --show-current` must print the Base Branch. Otherwise stop:
   `Run /ve-validate on <base-branch>: git switch <base-branch>`.
5. **Tracker sign-in check**, per `aire-workflow/common/tracker-sync.md` Section 1, for `Type`:
   - **JIRA**: the Atlassian MCP answers (`getAccessibleAtlassianResources`). Otherwise stop:
     `The Atlassian MCP is not connected. Connect it, then run /ve-validate again.`
   - **ADO**: run
     ```bash
     az devops project list --organization "<org-url>" --top 1 --query "value[].name" -o tsv
     ```
     `<org-url>` is the organization in `Project Key / Repo / Org` under `## Tracker` in `<docs>` —
     never a hardcoded organization. Exit 0 → signed in, however the user signed in:
     `az devops login` with a PAT, `az login`, or `AZURE_DEVOPS_EXT_PAT`. `az devops` not recognized →
     `az extension add --name azure-devops`, then run the check again. Any other failure → stop:
     `Not signed in to Azure DevOps for <org-url>. Run: az devops login --organization <org-url> and paste a PAT (Work Items: Read & write), then run /ve-validate again.`
   - **GITHUB**: covered by item 6.
   - **LOCAL**: no check.
6. The repository host is GitHub: `gh auth status` must succeed. Otherwise stop: `Run gh auth login first.`
7. **Worktrees free.** `.aire-test-plans/` must not exist, and on an open epic cycle neither must
   `.aire-docs/`. Either present → another terminal may be using it: stop, never force-remove it:
   `<folder> is open in this clone (another run may be using it). Close that run, or remove the worktree once nothing uses it, then run /ve-validate again.`

---

## Step 2: The Story

**Bug or enhancement cycle**: the story is the cycle's one ticket, from the archived
`## Story Tracker`. Ask nothing. Apply the code PR gate below.
`reports/unit-test-evidence/<unit-key>/evidence-manifest.md` must exist in `<docs>`; otherwise record
in the report that the evidence was not archived and use the project's standard test commands
(Step 3 item 3).

**Epic cycle**: for every story in the resolved Story Tracker of `<docs>` (the shared table plus the
`runtime-artifacts/stories/*/state.md` fragments, `common/parallel-work-state.md` Section 4), read
its code PR's state live (the gate below), and read its live tracker status to show it: fetch the item
per `aire-workflow/common/tracker-sync.md` Section 8 and map it back through the Section 4 table (LOCAL:
the Story Tracker's `Status`). Skip the question when the request already names a story.

```markdown
 Which story do you want to validate?

   A) 1.2 (PROJ-102) <title>   PR #41 merged   In Development
   B) 2.3 (PROJ-108) <title>   PR #47 merged   Ready for Testing
   X) Other (please describe after [Answer]: tag below)

[Answer]:
```

Offer only stories that pass the code PR gate. None to offer, say
`No story's code pull request has merged into <base-branch> yet.` and stop.

**The code PR gate** (every cycle type):
1. The code PR is the `PR` cell of the item's row in the resolved Story Tracker. On a bug or
   enhancement cycle also the `Bug PR` / `Enhancement PR` line of `## Branching`. A cell that reads
   `pending` is resolved live from the unit's branch (`common/parallel-work-state.md` Section 4 item 6:
   the `Branch:` line of the fragment's header, or the Bug or Enhancement Branch):
   `gh pr list --head <branch> --state all --json number,url,state,mergedAt,baseRefName`.
2. Read it live: `gh pr view <PR> --json state,baseRefName,mergeCommit,url`. Never trust the row's
   `Merged` column.
3. Refuse, naming it, and stop (a named story) or leave it out of the list:
   - no PR recorded or found: `<item> has no code pull request recorded — validate it once its code has merged.`
   - `OPEN` or `CLOSED`: `<item>'s code pull request <URL> is <OPEN | CLOSED> — validate it once it has merged.`
   - `MERGED` into another branch: `<item>'s code pull request <URL> merged into <baseRefName>, not into <base-branch>. /ve-validate checks only code on the Base Branch.`
4. Record `<merge>` = `mergeCommit.oid`; `git merge-base --is-ancestor <merge> HEAD` must succeed (the
   pull in Step 1 brought it in). Otherwise stop: `The merge commit of <URL> is not on <base-branch> yet: git pull --ff-only, then run /ve-validate again.`

Never read or check the tracker status for the gate.

---

## Step 3: Pre-Validation Checks

1. **Test plan** (`aire-workflow/common/branching-strategy.md` Section 7.3). `origin/<base-branch>`
   holds every test plan whose test-plan pull request has merged. `<cycle>` is the Test Plan Folder
   name without `test-plans/`.
   - The story's folder: epic, the folder under the Test Plan Folder starting `<TICKET-ID>-` (a story
     with no tracker ID: `story-<N.M>-`), found with
     `git ls-tree -d --name-only origin/<base-branch> <Test Plan Folder>`; bug or enhancement, the Test
     Plan Folder itself.
   - **Open epic cycle**: check for the cycle's open `[TEST]` pull request,
     `gh pr list --base <base-branch> --state open --json number,url,headRefName --search "head:test-plans/<cycle>"`,
     keeping a head that is `test-plans/<cycle>` or `test-plans/<cycle>-<n>`. When it changes the
     story's folder (`git diff --name-only origin/<base-branch> origin/<branch> -- <story folder>`
     lists a file), read the folder from that branch, with `git show origin/<branch>:<file>`: it holds
     the newer version, not merged yet. Otherwise read it from `origin/<base-branch>`.
   - **Archived epic, bug or enhancement**: read it from `origin/<base-branch>` (the plan rode the
     merged pull request; an archived epic has no open `[TEST]` PR, `branching-strategy.md`
     Section 7.5).

   Read `test-plan-summary.md` and every `*-test-steps.md` in it, and the `## System Under Test`
   block (the local base URL or port, the local services and the test data Step 5 needs). No test plan,
   ask:
   ```markdown
    No test plan found for <Story N.M | TICKET-ID>.

      A) Stop, and run /ve-implement <N.M | TICKET-ID> first   (recommended)
      B) Validate without a test plan
      X) Other (please describe after [Answer]: tag below)

   [Answer]:
   ```
   On B, skip Step 6 item 1 and the test-plan parts of item 2, and say so in the report.
2. **Requirements in scope.** From `stories.md`, the story's acceptance criteria (`AC-<n>`) and the
   requirement IDs it references. From `requirements.md`, the text of each of those requirements.
   A bug or enhancement: its ticket content and the acceptance criteria its archived `spec/` records.
3. **Test commands.**
   - **Unit and API contract**: the exact commands, working directories and coverage flags from the
     `Commands run` tables of the two evidence manifests. A manifest missing, use the project's
     standard unit or API test command for its stack and record that in the report. No
     `reports/api-contract-test-evidence/<unit-key>/` folder: the item had no API layer
     (`work-unit-artifacts.md` Section 1.1), and the API contract tests are not applicable.
   - **Integration and accessibility** (if applicable): the project's own scripts in its package
     manifest or build file. None, record `not applicable`.
   - **End-to-end** (if applicable): the story's Playwright specs under `tests/e2e/t<TICKET-ID>/` on
     the Base Branch, written by `/playwright-automate`. None, record `not applicable`.
   - **Unit coverage target**: `thresholds.unitTestCoverageMin` from `tests/.evals/config.json` (Read
     it from `<docs>`, else the working tree; 90 when neither has it).
4. **The story scope.**
   - **Files**: the `files` in `reports/unit-test-evidence/<unit-key>/coverage/changed-lines-coverage.json`
     plus the files of the story's code PR: `gh pr view <PR> --json files`. Code that only another
     story's PR changed is outside the scope, whether that story is built or not.
   - **Changed lines**: from the code PR's merge commit,
     `git diff --unified=0 <merge>^1 <merge> -- <files>`. When the merge commit does not give the
     change (it is unreachable), use the base and head of the unit evidence manifest's `Branch / head`
     line (`<branch> @ <head> · base <base>`) when both are reachable:
     `git diff --unified=0 <base> <head> -- <files>`.

---

## Step 4: Prepare the Code

1. Record the commit under test: `git rev-parse --short HEAD`.
2. Install the project's dependencies from its lockfile only (for example `npm ci`,
   `pip install -r requirements.txt`, `mvn -q dependency:resolve`, `dotnet restore`). Never add or
   upgrade a package. An install that fails is a BLOCKED result: record the error and go to Step 8.

---

## Step 5: Run the Tests

Run with the Step 3 commands and keep the full output of each run:

1. **Unit tests** (`tests/unit/`), with coverage. Record the coverage of the story's changed lines:
   covered lines over changed executable lines (Step 3 item 4), from the coverage report's line
   records. A changed file the coverage report does not measure counts as uncovered.
2. **API contract tests** (`tests/api/`), when applicable.
3. **Integration tests** (if applicable).
4. **End-to-end tests** (if applicable): `npx playwright test tests/e2e/t<TICKET-ID>`, headless, with
   `AUT_BASE_URL` set in the environment to the local base URL of the System Under Test block.
5. **Accessibility tests** (if applicable).

   When a test needs the application running, start it locally with the project's own start
   command (the System Under Test block points to it) and stop it after. Never point a test at DEV or
   any other deployed environment.
6. **Security scan**, for the tools the project's stack can run:
   - dependency audit: `npm audit --json`, `pip-audit`, `govulncheck ./...`,
     `dotnet list package --vulnerable --include-transitive`, or the OWASP dependency-check plugin;
   - static security: `semgrep --config auto`, `bandit -r src`, `gosec ./...`, or SpotBugs with
     find-sec-bugs;
   - the AIRE Security Baseline check:
     `node aire-workflow/hooks/check-security.cjs scan --all <story scope files>` (exit 1 = findings,
     each with its rule and `SECURITY-NN`). It scans only inside an AIRE workspace: on an open epic
     cycle, open `.aire-docs/` on the epic branch first (Step 9 item 1 commands, `git worktree add`
     then `git -C .aire-docs pull --ff-only`) and keep it open until Step 9. On an archived cycle the
     Base Branch is not an AIRE workspace and the check exits 0 without scanning: record it as
     `not run — no AIRE workspace (archived cycle)`, never as clean.

Never assume a result. A test run that does not start is a failure with its error. A failing test
counts only when it is one of the story's own tests or it exercises code in the story scope; other
failures are not reported here.

---

## Step 6: Check the Code and the Requirements

1. **Code against the test plan.** For every test case in the story's test plan (`TC-<PLAN>-<nn>`), read
   its preconditions, test data, steps and expected result, then crawl the code: start where the
   steps start (the screen, route, endpoint or command), follow the call path through handlers,
   services, validation and data access, and decide whether the code does what the case expects.
   For example, a step that submits an expired token and expects a 401 with a message means finding
   the token check, the status it returns and the message text. Check only the steps whose code is
   in the story scope. A case marked `TO CONFIRM` is checked against what the code does, and the open
   question is named in its row. Record for each case:
   - **Code verdict**:
     - `Matches`: the code does what the case expects;
     - `Differs`: the code does something else, and what it does instead;
     - `Missing`: no code implements the step;
     - `Out of scope`: every step of the case relies on code outside the story scope. Nothing more is
       recorded for it.
   - **Code evidence**: the file and line references that show the verdict. Every case in the story
     scope gets `Matches`, `Differs` or `Missing`, backed by references. A case about runtime
     behaviour (performance, rendering, accessibility, configuration) is judged from the code that
     produces it: the query and its limits, the markup and style rules, the settings it reads. Keep
     crawling until the references are found; never leave a case without a verdict.
   - **Test**: the unit, API contract, integration, end-to-end or accessibility tests that exercise
     the same behaviour and their Step 5 result, or `none`.

   Group the cases: happy path, edge cases, error handling, integration points, non-functional.
   A `Differs` or `Missing` case is an issue in Step 7, even when every test passes.
2. **Functional testing against the code.** In the story scope, check each of these against the
   code:
   - [ ] **Happy path scenarios** from the test plan: the code produces the expected result for each.
   - [ ] **Edge cases** from the test plan: the boundaries, empty and maximum inputs and limits the
     cases name are each handled the way the case expects.
   - [ ] **Error handling scenarios**: the test plan's error cases, and every error path in the
     story's changed code (invalid input, a failed call, a missing record). Each returns or shows
     what the requirements and the case expect, and none is swallowed silently.
   - [ ] **Integration points**: every call the story's code makes to another component, service,
     datastore or third party. The request and response match the contract the design documents
     name, and a failure of the call is handled.

   Each scenario gets a code verdict and code evidence, the way item 1 records them. A `Differs` or
   `Missing` scenario is an issue in Step 7.
3. **Requirements coverage.** For every acceptance criterion and requirement ID of the story, find at
   least one test that checks it and passed in Step 5. Read the test code; the test name
   alone is not proof. Each one is `Covered`, `Failing` (its test failed), `Not covered`, or
   `Out of scope` when only code outside the story scope delivers it.

---

## Step 7: Quality Gates and Issues

**Quality gates**, each with its target, actual value and evidence:

| Gate | Target |
|---|---|
| Unit test coverage of the story's changed lines | `unitTestCoverageMin` percent or more (90 when not configured) |
| The story's API contract tests (if applicable) | all passing |
| Integration tests of the story's code (if applicable) | all passing |
| End-to-end tests of the story's code (if applicable) | all passing |
| Accessibility tests of the story's code (if applicable) | all passing |
| Open Critical bugs linked to the story | 0 |
| Open High bugs linked to the story | 0 |
| Security scan | no Critical or High finding in the story scope |

Linked bugs: read per `aire-workflow/common/tracker-sync.md` Section 9.3 for `Type` — the linked bugs
still open, with their severity (JIRA: `priority` or the project's severity field; ADO:
`Microsoft.VSTS.Common.Severity`, or the `severity-<level>` tag `/raise-defect` sets; GITHUB: the
`severity:*` or `priority:*` label; LOCAL: the entry's severity). For a bug cycle, the ticket itself is
not counted.

**Issues.** A `Differs` or `Missing` test case, failing test, failing gate or `Not covered`
acceptance criterion or requirement in the story scope is an issue only when it is Critical or High.
Medium and Low findings, and anything outside the story scope, are not reported. Each issue is
numbered `ISSUE-<nn>`, with its evidence and, ready for `/raise-defect`, the five fields that skill
asks for (`.claude/skills/raise-defect/SKILL.md` Phase 1):
- **Title**: a concise summary of the defect;
- **Description**: what is wrong, naming the story's Tracker ID (so `tracker-sync.md` Section 9.3
  finds the bug once raised), with the steps to reproduce (the test case and the code path, file and
  line, or the command, working directory, commit and failing test), the expected result and the
  actual result;
- **Severity**: Critical (a core behaviour of the story is broken, data loss, a security finding) or
  High (an acceptance criterion fails, or a failed gate);
- **Environment Found**: `Local build of <base-branch> at <short sha>`;
- **Discovery Activity**: `Verification Engineer validation (/ve-validate)`;
- **Evidence**: the code references or the relevant lines of the test output.

**Overall status**: PASS (every gate passed, no issue), FAIL (any issue), BLOCKED (the tests could
not run).

---

## Step 8: Write the Validation Report

1. **Where to write it** — every cycle type the same way: the story's report branch
   `test/<TICKET-ID>-<kebab-title>`, opened in the `.aire-test-plans/` worktree exactly as
   `aire-workflow/common/branching-strategy.md` Section 7.6 items 1 and 2 say:
   ```bash
   git fetch origin --prune
   gh pr list --head test/<TICKET-ID>-<kebab-title> --state open --json number,url   # an open PR to reuse
   grep -qxF '.aire-test-plans/' .git/info/exclude || echo '.aire-test-plans/' >> .git/info/exclude
   # the branch is not on origin (never created, or deleted after its PR merged): create it
   git worktree add -b test/<TICKET-ID>-<kebab-title> .aire-test-plans origin/<base-branch>
   # the branch is on origin: reuse it
   git worktree add .aire-test-plans test/<TICKET-ID>-<kebab-title> && git -C .aire-test-plans pull --ff-only
   # ...and when it has no open PR, bring it up to date with the Base Branch
   git -C .aire-test-plans merge --no-ff origin/<base-branch>
   ```
   Write in `.aire-test-plans/<story folder>`. Never rebase or force-push the branch. A merge conflict
   → `git -C .aire-test-plans merge --abort`, stop and report it.
2. **File**: `validation-report-v<n>-<YYYY-MM-DD>.md` in the story's folder, where `<n>` is one
   higher than the highest `validation-report-v*` in that folder on `origin/test/<TICKET-ID>-<kebab-title>`
   (when it exists) or on `origin/<base-branch>` (1 when none). Never overwrite an earlier report.
   Write only the report: never edit a test-plan file.

```markdown
# Validation Report: <Story N.M | Bug | Enhancement> (<TICKET-ID>) <title>

**Date**: <YYYY-MM-DD>
**Validated by**: <session email>, with /ve-validate
**Test plan used**: <story folder> (<ref it was read from>)
**Code under test**: <branch> at <short sha>
**Code PR**: <URL>, merged into <base-branch> at <short merge sha>
**AIRE version**: <N, read live from CLAUDE.md>

## Summary

**Overall status**: PASS | FAIL | BLOCKED
**Story scope**: <the files checked>

<two or three plain sentences on what was checked and what was found>

**Recommendation**:
- [ ] Ready for sign-off
- [ ] Not ready: the issues below must be fixed
- [ ] Blocked: <reason>

## Code Against the Test Plan

| Test case | Group | Code verdict | Code evidence | Test | Result |
|-----------|-------|--------------|---------------|------------------|--------|
| TC-INT-01 | Happy path | Matches | <file:line, file:line> | <test file and name> | Pass |
| TC-API-03 | Error handling | Differs: returns 400, the case expects 401 | <file:line> | none | ISSUE-03 |
| TC-PERF-01 | Non-functional | Matches: the list query is paged at 50 rows | <file:line> | none | Pass |
| TC-INT-04 | Integration points | Out of scope | | | |

Matches <a>, differs <b>, missing <c>, out of scope <e>, of <total> test cases.

## Functional Testing

### Happy Path Scenarios
- <scenario>: <Matches | Differs | Missing> (<file:line>) <ISSUE-nn when one>

### Edge Cases
- <scenario>: <verdict> (<file:line>)

### Error Handling
- <test plan error case, or error path in the story's code>: <verdict> (<file:line>)

### Integration Points
- <call to a component, service, datastore or third party>: <verdict> (<file:line>)

## Requirements Coverage

| ID | Description | Status | Evidence (test) | Notes |
|----|-------------|--------|-----------------|-------|
| AC-1 | <text> | Covered | <test file and name> | |
| REQ-3 | <text> | Not covered | | ISSUE-02 |

Total <X>, covered <Y>, failing <Z>, not covered <W>, coverage <Y/X> percent.

## Test Execution Summary

| Tests | Command | Total | Passed | Failed | Skipped |
|-------|---------|-------|--------|--------|---------|
| Unit | <command> | | | | |
| API contract | <command, or "not applicable"> | | | | |
| Integration | <command, or "not applicable"> | | | | |
| End-to-end | <command, or "not applicable"> | | | | |
| Accessibility | <command, or "not applicable"> | | | | |

Unit coverage of the story's changed lines: <covered>/<changed> lines, <x> percent (target <unitTestCoverageMin> percent).
Failing tests in the story scope: <file and name of each, or "none">.

## Quality Gates

| Gate | Target | Actual | Status | Notes |
|------|--------|--------|--------|-------|

**Overall quality gate**: PASSED | FAILED

## Issues Found

| ID | Severity | Title | Description (steps to reproduce, expected, actual) | Environment Found | Discovery Activity |
|----|----------|-------|----------------------------------------------------|-------------------|--------------------|

## Test Evidence

<the summary lines and the failure output of each run>

## Recommendations

**Must fix before sign-off**: <the issues, or "none">
```

---

## Step 9: Publish, Log and Close

The audit entry — open epic cycle only, appended at the END of the story's own fragment
`runtime-artifacts/stories/<unit-key>/audit.md` on the epic branch (`common/parallel-work-state.md`
Section 3.1; `common/audit-logging.md` Sections 5 and 5.1: the timestamp from one real clock command,
`date -u +%Y-%m-%dT%H:%M:%SZ`). An archived cycle (a bug, an enhancement or an archived epic) writes no
audit entry: the archive is never edited.

```markdown
## Verification Engineer Validation (ve-validate)
**Timestamp**: <ISO 8601, real clock>
**User Email**: <session email, read live>
**User Input**: "<complete raw input>"
**AI Response**: "<validation report written and published>"
**TRACKER ITEM**: "<full tracker hyperlink, or the local Story ID>"
**Epic Link**: "<Epic URL from ## Tracker, or none>"
**Unit**: "<unit-key>"
**Code under test**: "<branch> at <short sha>"
**Code PR**: "<URL> merged at <short merge sha>"
**Result**: "<PASS | FAIL | BLOCKED>, <a>/<total> test cases match the code, <P> tests passing, <F> failing, <I> issues"
**Report**: "<report path>, [TEST-REPORT] PR <URL> (updated | raised)"
**AIRE VERSION**: "<N, read live from CLAUDE.md>"
**Context**: ve-validate skill

---
```

1. **Publish and log.** Ask nothing. Every cycle type publishes the report the same way
   (`aire-workflow/common/branching-strategy.md` Section 7.6 items 4 to 6):
   ```bash
   git -C .aire-test-plans add <story folder>
   git -C .aire-test-plans diff --name-only --cached | grep -v '^<story folder>'   # must print nothing
   git -C .aire-test-plans commit -m "Validation report for <Story N.M | Bug | Enhancement> (<TICKET-ID>)" -m "AIRE-Version: <N>"
   git -C .aire-test-plans push -u origin test/<TICKET-ID>-<kebab-title>
   # push rejected: git -C .aire-test-plans pull --no-rebase, then push once more
   git worktree remove .aire-test-plans
   ```
   - **Open `[TEST-REPORT]` PR**: the push updated it. Add one line to its body naming the report and
     its result, and the tracker line below when it is missing (`gh pr edit <n> --body-file <file>`).
   - **None open**: raise it into the Base Branch with the title
     `[TEST-REPORT][<TICKET-ID>] Test reports — <story or ticket title>`, the labels `ai-generated` and
     `aire-v<N>`, and a body listing the report with its result, carrying the tracker line below, and
     ending with `AIRE Framework: v<N>`:
     `gh pr create --base <base-branch> --head test/<TICKET-ID>-<kebab-title> --title "<title>" --body-file <file> --label "ai-generated" --label "aire-v<N>"`
     (create a missing label first with `gh label create`; read the labels back with `gh pr view`).
   - **Link the story to the pull request** — every cycle type, whether the PR was raised or updated
     by this run: the item is the story's Tracker ID (epic, including an `epic-bugfix` bugfix story)
     or the ticket's ID (bug, enhancement), linked per `aire-workflow/common/tracker-sync.md`
     Section 9.2 for `Type`. Read first, write only what is missing, then read back:

     | Type | Tracker line in the PR body | On the item |
     |---|---|---|
     | JIRA | `Tracker: <KEY>` | no remote link to the PR URL (`getJiraIssueRemoteIssueLinks`) → a comment `Test reports: <PR URL>` (Section 10) |
     | ADO | `AB#<ID>` | no Hyperlink to the PR URL (`az boards work-item show --id <ID> --expand relations`) → `az boards work-item relation add --id <ID> --relation-type "Hyperlink" --target-url "<PR URL>"` |
     | GITHUB | `Refs #<N>` | nothing more: the reference is the link |
     | LOCAL | `Story: <Story ID>` | nothing: no external object |

     Still missing after one retry → a non-blocking warning, shown in the closing block. Never remove
     a link someone else added.
   - **Open epic cycle only — log on the epic branch**, through the `.aire-docs/` worktree
     (`common/branching-strategy.md` Section 4 items 3 and 5). It is already open when Step 5 item 6
     opened it; otherwise open it:
     ```bash
     grep -qxF '.aire-docs/' .git/info/exclude || echo '.aire-docs/' >> .git/info/exclude
     git worktree add .aire-docs <epic-branch> && git -C .aire-docs pull --ff-only
     # append the audit entry to .aire-docs/runtime-artifacts/stories/<unit-key>/audit.md
     # (a missing fragment is created with the parallel-work-state.md Section 3.1 header)
     git -C .aire-docs add runtime-artifacts/stories/<unit-key>/audit.md   # plus reports/hooks-log/<unit-key>/ when the hooks wrote to it
     git -C .aire-docs diff --name-only --cached | grep -v -e '^runtime-artifacts/stories/<unit-key>/' -e '^reports/hooks-log/'   # must print nothing
     git -C .aire-docs commit -m "Audit: ve-validate Story <N.M>" -m "AIRE-Version: <N>"
     git -C .aire-docs pull --rebase && git -C .aire-docs push origin <epic-branch>
     git -C .aire-docs status --porcelain      # must print nothing
     git worktree remove .aire-docs
     git worktree prune
     ```
     Never force-remove a worktree. Files still listed → name them and leave `.aire-docs/` for the
     person to close.
2. **Clean the working tree.** The tree was clean at Step 1, so every path `git status --porcelain`
   now lists as untracked was created by this run: delete them. Never touch a tracked file.
3. **Print only this block:**

   ```markdown
   # Validation complete: <Story N.M | Bug | Enhancement> (<TICKET-ID>)

   **Report**: <report path>, in the [TEST-REPORT] pull request <URL>
   **Linked to the pull request**: <Tracker ID> <linked | NOT linked — <reason>; add the Section 9.2 tracker line to the pull request's body>
   **Result**: <PASS | FAIL | BLOCKED>. <I> Critical or High issues in the story's code.
   **Code against the test plan**: <a> of <total> test cases match the code, <b> differ, <c> missing,
   <e> out of scope.
   **Unit coverage of the story's changed lines**: <x> percent (target <unitTestCoverageMin> percent).
   **Tests**: <P> passing, <F> failing (unit<, API contract, integration, end-to-end, accessibility>).

   **Next step:** Read the report, then run /ve-regression for <Story N.M | TICKET-ID>.
   **Issues found:** read the report and decide. To reject, use ve-list-work Option B
   (`<N.M | TICKET-ID> reject`), and log each issue as a bug with /raise-defect, using the five
   fields the report prepared for it.
   ```

   Print the `Issues found` line only when the report has at least one issue. On an archived cycle (a
   bug, an enhancement or an archived epic) leave out the `ve-list-work Option B` sentence:
   `ve-list-work` has no role once the cycle is archived, so the line only says to log each issue
   with /raise-defect.

Say nothing after it.

---

## Critical Rules

- **Validate only merged code.** The item's own code PR (`[STORY]`, `[BUG]` or `[ENH]`) must have
  merged into the Base Branch, read live with `gh pr view`. Never read or check the tracker status for
  this gate; it is only shown in the story list.
- **Stay in the story scope.** Check only the story's own code, and report only Critical and High
  findings in it. Never report code another story owns, built or not.
- **Every test case of the plan gets a code verdict**, backed by file and line references. Passing
  tests never stand in for reading the code.
- **Actually run the tests.** Never assume a result; a run that cannot start is a failure.
- **Every acceptance criterion and requirement of the story gets a status**, backed by a named test.
- **Run only on the Base Branch** for every cycle type — never a cycle, story, test-plan or report
  branch — with a clean working tree, and never switch it.
- **The report always goes through the story's own `[TEST-REPORT]` pull request**, from the branch
  `test/<TICKET-ID>-<kebab-title>` (`common/branching-strategy.md` Section 7.6) — never the cycle's
  `[TEST]` pull request or the `[BUG]`/`[ENH]` pull request; an archived cycle is never edited, so a
  bug, enhancement or archived-epic run writes no audit entry.
- **Link the story to that pull request** (`common/tracker-sync.md` Section 9.2) on every run — the
  epic story, the bug or the enhancement — whether the pull request was raised or updated.
- **The audit entry goes only into the story's own fragment** on an open epic cycle, never the shared
  `runtime-artifacts/audit.md`. Never force-remove a worktree.
- **Never run anything against a deployed environment.**
- **Never change status, code, tests or the test plan, and never raise a bug.** Issues carry the five
  `/raise-defect` fields; the Verification Engineer raises them.
- **Never overwrite an earlier report.**
