---
name: ve-execute
description: >
  Executes ONE story's manual test plan in the browser, for the Verification Engineer, through Claude
  in Chrome. The story, bug or enhancement must have its own code PR ([STORY], [BUG] or [ENH]) merged
  into the Base Branch, read live with gh, whatever its tracker status (JIRA, ADO, GitHub or LOCAL).
  Runs against the application on localhost (the URL in the test plan's System Under Test block, or one
  the Verification Engineer gives) or against a deployed environment such as DEV (a URL the
  Verification Engineer gives). Reads the story's test-plan folder, sorts every test case into
  Automatable, Partial (a person does one step) or Manual-only, then runs each Automatable and Partial
  case in its own subagent, one at a time, and records Pass, Fail or Blocked with text evidence (no
  screenshots, no recordings). Writes execution-report-v<n>-<YYYY-MM-DD>.md into the story's test-plan
  folder, published through the story's own [TEST-REPORT] PR from the branch test/<TICKET-ID>-<title>,
  with the story or ticket linked to that PR. Never changes story or bug status, never edits code, test
  steps or any test-plan file (test-plan-summary.md included), and never raises a bug.
when_to_use: >
  Trigger when the user says: "ve-execute", "/ve-execute 1.2", "/ve-execute PROJ-123",
  "execute the test plan for story 1.2", "run the manual tests for PROJ-123", "run the test steps in the
  browser", "execute story 1.2 on DEV", "execute story 1.2 on localhost", "qa execute".
allowed-tools: Read Grep Glob Edit Write Bash Agent ToolSearch mcp__claude-in-chrome
---

# ve-execute: Run One Story's Manual Test Plan in the Browser

The Verification Engineer runs this once a story's code has merged, usually after `/ve-validate` and
`/ve-regression`. It does the clicking the Verification Engineer would otherwise do by hand: it reads
each test case (`TC-<PLAN>-<nn>`) of the story's test plan, carries out its steps in Chrome against the
running application, and checks each expected result against what the page shows.

It complements the other checks and replaces none of them:
- `/ve-validate` reads the code and never runs the application.
- `/ve-regression` reruns the automated tests.
- `/ve-execute` runs the application and never reads the code.
- `/playwright-automate` is separate: it turns an approved plan into Playwright tests, through its own
  Automation PR.

**Environments.** Both are run by the Verification Engineer and handled the same way. The only
differences are the URL and the environment label written into the report. Helix test plans target the
LOCAL instance (`aire-workflow/implementation/test-plan.md`, `## System Under Test`), so localhost is
the default.

| | Localhost | A deployed environment (for example DEV) |
|---|---|---|
| URL | The `Local base URL / port` row of the test plan's System Under Test block, or the URL the Verification Engineer gives (for example `http://localhost:3000`) | The URL the Verification Engineer gives |
| Who starts the application | The Verification Engineer, from a local checkout | The team's CI/CD has deployed it |
| Gate | The item's code PR merged into the Base Branch | The item's code PR merged into the Base Branch |
| Build check | Warns when the local build does not contain the code PR's merge commit | None possible: the report records the merge commit the deployment must contain |
| Report (and, on an open epic cycle, the audit entry) | Yes. The report's `Environment` line says `localhost` | Yes. The report's `Environment` line carries the name the Verification Engineer gives (for example `DEV`) |

**Where it runs.** Start it on any branch. It finds the cycle on origin and never switches the branch
the working tree holds. Every write goes through a worktree (`.aire-test-plans/`, `.aire-docs/`), so the
working tree, and an application running from it on localhost, is never touched.

| | Epic cycle (open) | Archived epic | Bug or enhancement |
|---|---|---|---|
| Item | an epic story, or an `epic-bugfix` bugfix story, of the cycle | a story of the archived epic | the cycle's one ticket, or the ticket named in the request |
| Documents (`<docs>`) read from | `origin/<epic-branch>` | `aire-archives/epics/<EPIC-ID>-<slug>/` on `origin/<base-branch>` | `aire-archives/bugs/<ID>-<slug>/` or `aire-archives/enhancements/<ID>-<slug>/` on `origin/<base-branch>` (the `[BUG]`/`[ENH]` PR carries the archive) |
| Test plan read from | `common/branching-strategy.md` Section 7.3: the open `[TEST]` PR's branch (`test-plans/<cycle>` or `test-plans/<cycle>-<n>`) when it changes the story's folder, else `origin/<base-branch>` | `origin/<base-branch>` | `origin/<base-branch>` (the plan rode the merged `[BUG]`/`[ENH]` PR) |
| Report goes | through the story's `[TEST-REPORT]` PR (Section 7.6) | through the story's `[TEST-REPORT]` PR (Section 7.6) | through the ticket's `[TEST-REPORT]` PR (Section 7.6) — never the bug or enhancement branch, never attached to the ticket instead |
| Item linked to that PR | the story's Tracker ID (`common/tracker-sync.md` Section 9.2) | the story's Tracker ID (Section 9.2) | the ticket's ID (Section 9.2) |
| Audit entry | the story's own fragment `runtime-artifacts/stories/story-<N.M>/audit.md` on the epic branch, through `.aire-docs/` | none — the archive is never edited | none — the archive is never edited |

A bug or enhancement cycle archives itself on its PR before that PR merges (`archive-epic`), so by the
time its code PR has merged the cycle is archived, and its state is read from the archive. The report
is published through the story's own report PR, `common/branching-strategy.md` Section 7.6, every cycle
type the same way: the branch `test/<TICKET-ID>-<kebab-title>` (the story's test-plan folder name, cut
at a hyphen to stay within 60 characters; always this one branch, never `-2`, `-3`) and the title
`[TEST-REPORT][<TICKET-ID>] Test reports — <story or ticket title>`.

**Context management.** Each test case runs in its own subagent, so the browser work (page reads,
clicks, retries) never fills the main session. The subagents run **one at a time, never in parallel**:
they all drive the same Chrome. The main session holds only the plan and the short result block each
subagent returns.

**Boundaries:**
- Never changes a story or bug status, never raises a bug, never edits code, tests or test steps.
- Writes only its report and, on an open epic cycle, one audit entry. Never edits a test-plan file
  (`*-test-steps.md`, `test-plan-summary.md`). Links the story or ticket to the `[TEST-REPORT]` PR it
  raises or updates.
- Never types a password, one-time code or payment detail. The Verification Engineer signs in.
- Never clicks a control that opens a browser dialog (`alert`, `confirm`, `prompt`) or a native window
  (Save As, Print, a file picker, a permission prompt). Such a step is a step for a person.
- Captures no screenshots to disk and no recordings. Evidence is text.
- Never force-removes a worktree. `.aire-docs/` or `.aire-test-plans/` already present means another
  terminal may be using it (Step 8).

---

## Step 1: Preconditions and the Cycle

1. **Find the cycle.** `git fetch origin --prune`, then list the `origin/epic/*`, `origin/bug/*` and
   `origin/enhancement/*` branches that still hold `runtime-artifacts/aire-state.md`
   (`git cat-file -e <ref>:runtime-artifacts/aire-state.md` succeeds;
   `common/branching-strategy.md` Section 4 item 5). A story or Tracker ID in the request selects the
   cycle whose state holds it (`git grep -l "<ID>" <refs> -- runtime-artifacts/`). Otherwise one open
   cycle, use it; several, ask which, listing each branch with its Parent Epic:
   ```markdown
    Which cycle do you want to execute a test plan for?

      A) epic/PROJ-50-checkout    (Parent Epic PROJ-50)
      B) epic/PROJ-77-reporting   (Parent Epic PROJ-77)

   [Answer]:
   ```
   `<ref>` is that cycle branch on origin, and every `<docs>` read below is
   `git show <ref>:runtime-artifacts/...` (lists with `git ls-tree -r --name-only <ref> -- <folder>`).
   **No open cycle holds the named ID**: find its archive on the Base Branch,
   `git ls-tree -d --name-only origin/<base-branch> aire-archives/epics/ aire-archives/bugs/ aire-archives/enhancements/`,
   and the archive whose `runtime-artifacts/` holds the ID
   (`git grep -l "<ID>" origin/<base-branch> -- aire-archives/`; a bug or enhancement archive is the
   folder starting `<TICKET-ID>-`). Read its state with
   `git show origin/<base-branch>:aire-archives/<type>/<ID>-<slug>/runtime-artifacts/aire-state.md`.
   This is an **archived epic** or an **archived ticket**. The Base Branch name comes from that archived
   `## Branching`; when it cannot be read yet, try `origin/HEAD`. No open cycle and no ID named: ask for
   the story or ticket ID once. No archive found, stop:
   `<ID> belongs to no AIRE cycle this skill can see.`
2. Read `## Tracker` (Type, Parent Epic, Project Key / Repo / Org) and `## Branching` (Base Branch, the
   cycle branch, Test Plan Folder) from that state.
3. **Tracker sign-in check**, by `## Tracker` -> `Type` (`common/tracker-sync.md` Section 1):
   - **JIRA**: the Atlassian MCP answers (`atlassianUserInfo`). No answer, stop:
     `The Atlassian MCP is not connected. Connect it, then run /ve-execute again.`
   - **ADO**: run
     ```bash
     az devops project list --organization "<org-url>" --top 1 --query "value[].name" -o tsv
     ```
     `<org-url>` is the organization part of `Project Key / Repo / Org` (`<org-url> / <project>`) in the
     state read in item 1, never a hardcoded organization. Exit 0 means signed in, however the user
     signed in: `az devops login` with a PAT, `az login`, or `AZURE_DEVOPS_EXT_PAT`. Never use
     `az account show`: it is empty after a PAT sign-in. `az devops` not recognized, run
     `az extension add --name azure-devops`, then the check again. Any other failure, stop:
     `Not signed in to Azure DevOps for <org-url>. Run: az devops login --organization <org-url> and paste a PAT (Work Items: Read & write), then run /ve-execute again.`
   - **GITHUB**: covered by item 4.
   - **LOCAL**: nothing to check.
4. The repository host is GitHub: `gh auth status` must succeed. Otherwise stop: `Run gh auth login first.`
5. **Claude in Chrome.** Load the browser tools in one call:
   `ToolSearch` with `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text`.
   Then call `tabs_context_mcp`. No browser tools, or no connected browser, stop:
   `Claude in Chrome is not connected. Open Chrome, turn on the Claude in Chrome extension, then run /ve-execute again.`

---

## Step 2: The Item and Its Code PR

**Bug or enhancement (archived ticket)**: the item is the ticket. Ask nothing.

**Epic cycle, open or archived**: read the resolved Story Tracker (`common/parallel-work-state.md`
Section 4: the shared `## Story Tracker` plus every `runtime-artifacts/stories/*/state.md` fragment,
the row with the later `Recorded` winning; an archived epic's fragments are already folded into the
shared table). For every row, read its code PR as below. Skip the question when the request already
names a story. List only the stories whose code PR has merged into the Base Branch; the live tracker
status is shown for information only and is never checked (read per `common/tracker-sync.md`
Section 8: JIRA `getJiraIssue` status; ADO `System.State`; GITHUB the `status:*` label; LOCAL the
row's `Status`).

```markdown
 Which story do you want to execute?

   A) 1.2 (PROJ-102) <title>   code PR #41 merged   (tracker: In Development)
   B) 2.3 (PROJ-108) <title>   code PR #47 merged   (tracker: Ready for Testing)

[Answer]:
```

**The code PR gate**, read live, for both environments — the same gate as `/playwright-automate`
(`extensions/testing/playwright-automation/playwright-automation.md` PW-02). The code PR is the `PR`
column of the item's row: an epic story's `[STORY]` PR, a bug's `[BUG]` PR, an enhancement's `[ENH]` PR.
`PR` empty or `pending` → resolve it live from the unit's branch,
`gh pr list --head <branch> --state all --json number,url,state,mergedAt,baseRefName`
(`common/parallel-work-state.md` Section 4 item 6). Then read it:

```bash
gh pr view <PR> --json state,baseRefName,mergeCommit,url
```

It passes only when `state` is `MERGED` and `baseRefName` is the Base Branch. Keep `mergeCommit.oid`
as `<merge>` (Step 3). **The tracker status is never read or checked for the gate**: a merged story is
executable whether it is still `In Development` or already `Ready for Testing`.

| Code PR | Refusal |
|---|---|
| None recorded and none found | `<ID> has no code PR yet. Execute it once its code PR has merged into <base-branch>.` |
| `OPEN` or `CLOSED` | `The code PR of <ID> (#<n>) is <state>. Execute it once it has merged.` |
| Merged into another branch | `The code PR of <ID> (#<n>) merged into <branch>, not <base-branch>.` |

None to offer: `No story of <cycle> has its code PR merged into <base-branch> yet.` and stop.

---

## Step 3: The Test Plan and the Environment

1. **Read the test plan** from the ref in the "Where it runs" table (`common/branching-strategy.md`
   Section 7.3): `test-plan-summary.md` and every `*-test-steps.md` in the item's folder (an epic: the
   folder starting `<TICKET-ID>-` under the Test Plan Folder, or `story-<N.M>-` for a story with no
   Tracker ID; a bug or enhancement: the Test Plan Folder itself; Section 7.1). On an epic, find the
   cycle's open `[TEST]` PR with
   `gh pr list --base <base-branch> --state open --json number,headRefName --search "head:test-plans/<cycle>"`
   and use its branch only when `git diff --name-only origin/<base-branch>...origin/<head> -- <folder>`
   lists a file. List with `git ls-tree -r --name-only <ref> -- <folder>` and read with
   `git show <ref>:<file>`. No test plan, stop:
   `No test plan found for <Story N.M | TICKET-ID>. Run /ve-implement <N.M | TICKET-ID> first.`
2. **Parse each test case** (`### TC-<PLAN>-<nn> — <title>`, `implementation/test-plan.md` Step 3):
   Traces to, Type, Priority, Preconditions, Test data, Steps, Expected result, Pass/Fail criteria,
   Cleanup. Read each file's `## System Under Test` block (`Local base URL / port`, `Local services
   that must be up`, `Test data / accounts to seed`).
3. **Ask the environment**:
   ```markdown
    Where do you want to execute the test plan for <Story N.M | TICKET-ID>?

      A) Localhost: <Local base URL / port from the System Under Test block>, or a URL you give
      B) A deployed environment, such as DEV: you give its name and URL

   [Answer]:
   ```
   - **A, the block says `TO CONFIRM`** or holds no URL: ask once for the local base URL. Also ask
     which branch and commit the local application was built from (default: this working tree's
     `git branch --show-current` and `git rev-parse --short HEAD`). Check
     `git merge-base --is-ancestor <merge> <commit>` with `<merge>` from Step 2. Not an ancestor, warn
     once:
     `The local build at <commit> does not contain the merge of <TICKET-ID> (<merge>). Continue anyway? (yes / stop)`
   - **A, a URL whose host is not loopback** (`localhost`, `127.0.0.1`, `[::1]`, a name ending
     `.localhost`): it is a deployed environment, so treat the answer as B.
   - **B**: ask for the environment name (default `DEV`) and its base URL. The deployment cannot be
     checked from here: the report names `<merge>`, the commit the deployment must contain.
   - Only `http` or `https` URLs are accepted.
4. **Record the build under test**: localhost, `<branch> at <short sha>`; a deployed environment,
   `<name> deployment at <URL>, must contain merge <short merge sha>`.

---

## Step 4: Sort the Test Cases

Give every test case one of three labels. Read only its Type, Steps, Expected result and Test data.

| Label | When |
|---|---|
| **Automatable** | Every step is a browser action on the application (open a page, click, type, choose, upload a file the Test data names on this machine, read what the page shows), and every expected result is visible on the page |
| **Partial** | All of the above, except one or more steps a person must do: sign in, or sign in as another account; enter a one-time code, MFA or CAPTCHA; read an email or SMS; confirm a browser dialog; use a native window (Save As, Print, a file picker for a file not on this machine); grant a browser permission; act as a second user at the same time |
| **Manual-only** | Type `Performance`, `Contract` or `API` (needs a load tool or an API client); an Accessibility case that needs a screen reader or a contrast measurement; any step that needs a database query, log files, developer tools, a command line or a cloud console; a wait longer than 10 minutes |

Show the list and let the Verification Engineer change any label:

```markdown
 Test cases for <Story N.M | TICKET-ID> on <localhost | <environment name>> <URL>:

   TC-E2E-01  P1  Automatable   user resets password from the login page
   TC-E2E-02  P2  Partial       step 4: open the reset email (a person does this step)
   TC-SEC-01  P1  Automatable   locked account shows the lockout message
   TC-PERF-01 P2  Manual-only   performance target needs a load tool

 <a> automatable, <p> partial, <m> manual-only. Manual-only cases are not run; you test them by hand.

 Reply "go" to start, or change a label, for example "TC-SEC-01 manual" or "TC-E2E-02 automatable".

[Answer]:
```

Apply each change and show the list again until the answer is `go`.

---

## Step 5: Sign In

1. Open a tab with `tabs_create_mcp` and `navigate` it to the base URL.
2. Ask the Verification Engineer to sign in themselves:
   ```markdown
    A Chrome tab is open at <URL>. Sign in there with the test account the test plan names
    (<account from Test data, or "the account the System Under Test block names">), make sure no
    one-time code or MFA prompt is waiting, then reply "ready".

   [Answer]:
   ```
3. On `ready`, read the tab with `get_page_text`. It still shows a sign-in form: say so and ask again.
   Then close the tab. The browser session (cookies) carries to the tabs the subagents open.

---

## Step 6: Execute Each Test Case

For each Automatable and Partial test case, in the order the test plan lists them (an `E2E` case
before the cases that depend on the data it creates, when the Preconditions say so), launch **one
subagent** with the `Agent` tool (`subagent_type: general-purpose`), wait for its result, then launch
the next. **Never launch two at once.**

**The subagent prompt** (fill every `<...>`; pass only this test case, never the whole plan):

```markdown
You are executing ONE manual test case in Chrome for a Verification Engineer. You report what you
observe. You never change code, files, tickets or statuses.

Application base URL: <URL>   (environment: <localhost | environment name>)
Test case: <TC-ID> — <title>
Preconditions: <Preconditions>
Test data: <Test data>
Steps:
<numbered steps, verbatim>
Expected result:
<bullets, verbatim>
Pass/Fail criteria: <verbatim>
Cleanup: <verbatim>
Steps a person does: <step numbers and what the person does, or "none">
<Only when continuing after a person's step: "Steps 1 to <k> are already done in tab <tabId>, and the
Verification Engineer has just done step <k+1>. Continue in tab <tabId> from step <k+2>.">

How to work:
1. Load the browser tools in ONE call: ToolSearch with
   "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__find,mcp__claude-in-chrome__form_input,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__get_page_text".
   If they do not load, return RESULT: BLOCKED with "Chrome tools unavailable in the subagent".
2. Unless told to continue in an existing tab, call tabs_context_mcp, then open a NEW tab with
   tabs_create_mcp. Never use a tab you did not open or were not given.
3. Do the steps in order, exactly as written, with the test data given. Prefer find, form_input and
   get_page_text; take a screenshot only to look at the page, never with save_to_disk.
4. Stay on the application's host. A step that leads to another site, or needs a password, a one-time
   code, an email or SMS, a browser dialog (alert, confirm, prompt), a native window (Save As, Print,
   file picker) or a browser permission prompt: do NOT do it. Stop and return RESULT: NEEDS_PERSON
   with the step number and what the person must do, and leave the tab open.
5. A browser dialog appears on its own and the page stops responding: return RESULT: BLOCKED with
   "browser dialog open; a person must close it".
6. Check every expected result bullet against what the page shows. All match: PASS. Any one does not:
   FAIL, at the step where it was first seen. A step that cannot be done (an element missing, an
   error page, the application unreachable): FAIL when the test case's own steps or expectations
   explain it, otherwise BLOCKED, with the reason. Retry an action at most twice before deciding.
7. After PASS or FAIL, do the Cleanup when every cleanup step is a browser action; otherwise say why
   not. Then close your tab with tabs_close_mcp (not when returning NEEDS_PERSON).
8. Return ONLY this block, nothing else. Quote page text exactly, at most 300 characters per field:

RESULT: PASS | FAIL | BLOCKED | NEEDS_PERSON
TEST CASE: <TC-ID>
STOPPED AT STEP: <n | none>
EXPECTED: <the expected result that was checked, or that failed>
ACTUAL: <what the page showed: message, value, page state>
URL: <the page URL at that moment>
PERSON MUST: <for NEEDS_PERSON: what the person does at that step | none>
TAB: <tab id when NEEDS_PERSON | closed>
CLEANUP: <done | not possible: why | none>
NOTES: <one line, or none>
```

**After each result:**
- **NEEDS_PERSON**: ask the Verification Engineer, naming the tab:
  `<TC-ID> step <n>: <PERSON MUST>. Do it in the open Chrome tab, then reply "done" (or "skip" to mark this test case Blocked).`
  On `done`, launch a continuation subagent with the "continue in tab" line filled in. On `skip`,
  record Blocked, `skipped by the Verification Engineer at step <n>`, and close the tab.
- **BLOCKED "Chrome tools unavailable in the subagent"** on the first test case: ask once,
  `Subagents cannot use Claude in Chrome here. Run the test cases in this session instead, one at a time? (yes / stop)`.
  On yes, run each remaining case in this session with the same instructions, and keep only its
  result block from each.
- **BLOCKED "browser dialog open"**: ask the Verification Engineer to close the dialog, then continue
  with the next test case.
- **The application is unreachable** on two test cases in a row: stop executing, mark the rest
  Blocked with `application unreachable at <URL>`, and go to Step 7. On localhost the System Under
  Test block applies: a local run that never started is a blocker on the dev team, not a functional
  failure.
- Record each block as soon as it returns. Keep nothing else from the subagent.

---

## Step 7: Results and Linked Defects

1. **Overall status**: FAIL when any test case failed; BLOCKED when no test case could be run, or
   every run case is Blocked; otherwise PASS. Manual-only cases do not count toward it, but the
   report names them as still to be tested by hand.
2. **Linked defects**: read the bugs already linked to the item per `common/tracker-sync.md`
   Section 9.3 for `## Tracker` -> `Type` (JIRA: `getJiraIssue` `issuelinks` plus the `text ~` search;
   ADO: the `System.LinkTypes.Related` targets whose `System.WorkItemType` is Bug; GITHUB:
   `gh issue list --label bug --search "#<N> in:body,comments"`; LOCAL: the `BUG-LOCAL-<n>` entries
   that name the item), with their title and live status. A bug's own cycle ticket is never counted as
   linked to itself. A bug whose title contains a test case ID fills that case's `Defect raised` cell.
3. **For each failure**, prepare the five fields `/raise-defect` asks for
   (`.claude/skills/raise-defect/SKILL.md` Phase 1):
   - **Title**: `<TC-ID>: <what failed, in a few words>`. Keeping the test case ID in the bug title
     lets the next `/ve-execute` run fill the report's `Defect raised` cell.
   - **Description**: what failed, the linked story, then the steps to reproduce (the environment and
     URL, the test data, and the test case's steps up to and including the failed step), the expected
     result and the actual result from the result block, and the page at failure.
   - **Severity**: suggested P1 to High, P2 to Medium, P3 to Low. The Verification Engineer decides
     the final severity, and Critical.
   - **Environment found**: `<localhost | environment name> <URL>, build <build under test>`.
   - **Discovery activity**: `Manual test execution with /ve-execute`.

---

## Step 8: Write the Execution Report

1. **Where to write it** — every cycle type the same way: the item's report branch
   `test/<TICKET-ID>-<kebab-title>`, opened in the `.aire-test-plans/` worktree exactly as
   `common/branching-strategy.md` Section 7.6 items 1 and 2 say, and write in the item's folder inside
   `.aire-test-plans/` (an epic: `<Test Plan Folder><story folder>/`; a bug or enhancement: the Test
   Plan Folder itself):
   ```bash
   git fetch origin --prune
   gh pr list --head test/<TICKET-ID>-<kebab-title> --state open --json number,url   # an open [TEST-REPORT] PR
   grep -qxF '.aire-test-plans/' .git/info/exclude || echo '.aire-test-plans/' >> .git/info/exclude
   # the branch is not on origin (never created, or deleted after its PR merged): create it
   git worktree add -b test/<TICKET-ID>-<kebab-title> .aire-test-plans origin/<base-branch>
   # the branch is on origin: reuse it
   git worktree add .aire-test-plans test/<TICKET-ID>-<kebab-title> && git -C .aire-test-plans pull --ff-only
   # ...and when it has no open PR, bring it up to date with the Base Branch
   git -C .aire-test-plans merge --no-ff origin/<base-branch>
   ```
   Never rebase or force-push the branch. A merge conflict →
   `git -C .aire-test-plans merge --abort`, stop and report it.
   - **`.aire-test-plans/` or `.aire-docs/` already exists**: another terminal may be using it (for
     example `/ve-list-work`, `/ve-validate` or a `[TEST]` PR write). Never remove it. Ask:
     `<worktree> is open, possibly in another terminal. Finish there, then reply "retry". Reply "remove" only if no other terminal is using it.`
     On `remove`: `git worktree remove <worktree>` (no `--force`; a refusal means it holds changes,
     so stop and say so).
2. **File**: `execution-report-v<n>-<YYYY-MM-DD>.md` in the item's folder, where `<n>` is one higher
   than the highest `execution-report-v*` in that folder on `origin/test/<TICKET-ID>-<kebab-title>`
   (when it exists) or on `origin/<base-branch>` (1 when none). Never overwrite an earlier report.
   Write only the report: never edit a test-plan file. The date and every timestamp come from a real clock:
   `date -u +%Y-%m-%dT%H:%M:%SZ`.

```markdown
# Execution Report: <Story N.M | Bug | Enhancement> (<TICKET-ID>) <title>

**Date**: <YYYY-MM-DD>
**Executed by**: the Verification Engineer, with /ve-execute (Claude in Chrome)
**Environment**: <localhost | environment name> <URL>
**Build under test**: <<branch> at <short sha> | <name> deployment at <URL>, must contain merge <sha>>
**Code PR**: <[STORY] | [BUG] | [ENH]> #<n> <URL>, merged into <base-branch> as <merge sha>
**Test plan used**: <folder>, read from <ref>
**Evidence**: text only (no screenshots or recordings captured)
**AIRE version**: <N, read live from CLAUDE.md>

## Summary

**Overall status**: PASS | FAIL | BLOCKED
**Test cases**: <total>. Pass <a>, Fail <b>, Blocked <c>, Manual-only (not run) <m>.

<two or three plain sentences on what was executed and what was found>

**Recommendation**:
- [ ] Ready to approve, once the manual-only test cases below pass by hand
- [ ] Not ready: the failures below need a decision
- [ ] Blocked: <reason>

## Results

| Test case | Traces to | Type | Priority | Run as | Result | Stopped at | Defect raised |
|-----------|-----------|------|----------|--------|--------|------------|---------------|
| TC-E2E-01 | AC-1 | E2E | P1 | Automatable | Pass | | |
| TC-SEC-01 | AC-2 | Security | P1 | Automatable | Fail | step 3 | |
| TC-E2E-02 | AC-1 | E2E | P2 | Partial | Pass | | |
| TC-PERF-01 | AC-3 | Performance | P2 | Manual-only | Not run | | |

## Failures

### <TC-ID>: <title>
Fields for /raise-defect:
- **Title**: <TC-ID>: <what failed>
- **Description**: <what failed, in one or two sentences>. Linked story: <Story N.M | TICKET-ID>.
  Steps to reproduce:
  1. Open <URL> (<environment>), signed in as <account>.
  2. <test case steps up to and including the failed step>
  Expected result: <expected>
  Actual result: <actual, quoted from the page>
  Page at failure: <URL>
- **Severity**: <High | Medium | Low> (suggested from priority <P1 | P2 | P3>)
- **Environment found**: <localhost | environment name> <URL>, build <build under test>
- **Discovery activity**: Manual test execution with /ve-execute

## Blocked

- <TC-ID>: <reason>

## Steps Done by the Verification Engineer

- <TC-ID> step <n>: <what the person did>

## Manual-only Test Cases (test these by hand)

- <TC-ID>: <reason it was not run in the browser>

## Cleanup

- <TC-ID>: <done | not possible: why>
```

Omit a section with nothing in it, except `## Summary` and `## Results`.

---

## Step 9: Publish, Log and Close

The audit entry — open epic cycle only, appended at the end of the story's own fragment
`runtime-artifacts/stories/story-<N.M>/audit.md` on the epic branch (`common/parallel-work-state.md`
Sections 2 and 3.1; `common/audit-logging.md` Sections 5 and 5.1). An archived epic, bug or
enhancement writes no audit entry: the cycle is archived, and the archive is never edited:

```markdown
## Verification Engineer Execution (ve-execute)
**Timestamp**: <ISO 8601, real clock>
**User Email**: <session email, read live>
**User Input**: "<complete raw input>"
**AI Response**: "Executed the test plan of <Story N.M> in the browser and published the report"
**TRACKER ITEM**: "<full tracker hyperlink, or the local Story ID>"
**Epic Link**: "<Epic URL from ## Tracker, or none>"
**Unit**: "story-<N.M>"
**Environment**: "<localhost | environment name> <URL>, build <build under test>"
**Result**: "<PASS | FAIL | BLOCKED>, <a> pass, <b> fail, <c> blocked, <m> manual-only of <total> test cases"
**Report**: "<report path>, [TEST-REPORT] PR <URL> (updated | raised)"
**AIRE VERSION**: "<N, read live from CLAUDE.md>"
**Context**: ve-execute skill

---
```

1. **Publish and log.** Ask nothing. Every cycle type publishes the report the same way
   (`common/branching-strategy.md` Section 7.6 items 4 to 6):
   ```bash
   git -C .aire-test-plans add <item folder>
   git -C .aire-test-plans diff --name-only --cached | grep -v '^<item folder>'   # must print nothing
   git -C .aire-test-plans commit -m "Execution report for <Story N.M | Bug | Enhancement> (<TICKET-ID>)" -m "AIRE-Version: <N>"
   git -C .aire-test-plans push -u origin test/<TICKET-ID>-<kebab-title>
   # push rejected: git -C .aire-test-plans pull --no-rebase, then push once more
   git worktree remove .aire-test-plans
   ```
   - **Open `[TEST-REPORT]` PR**: the push updated it. Add one line to its body naming the report and
     its result (`gh pr edit <n> --body-file <file>`).
   - **None open**: raise it into the Base Branch with the title
     `[TEST-REPORT][<TICKET-ID>] Test reports — <story or ticket title>`, the labels `ai-generated` and
     `aire-v<N>`, and a body naming the report with its result, carrying the tracker line of
     `common/tracker-sync.md` Section 9.2, and ending with `AIRE Framework: v<N>`:
     `gh pr create --base <base-branch> --head test/<TICKET-ID>-<kebab-title> --title "<title>" --body-file <file> --label "ai-generated" --label "aire-v<N>"`
     (create a missing label first with `gh label create`; read the labels back with `gh pr view`).
   - **Link the item to the pull request** — every cycle type, whether the PR was raised or updated
     by this run, per `common/tracker-sync.md` Section 9.2: the item is the story's Tracker ID (epic,
     including an `epic-bugfix` bugfix story) or the ticket's ID (bug, enhancement). Read first, write
     only what is missing, then read back:
     | Type | In the PR body | On the item |
     |---|---|---|
     | JIRA | `Tracker: <KEY>` | no remote link to the PR URL (`getJiraIssueRemoteIssueLinks`) → a comment `Test reports: <PR URL>` (Section 10) |
     | ADO | `AB#<ID>` | no Hyperlink to the PR URL (`az boards work-item show --id <ID> --expand relations`) → `az boards work-item relation add --id <ID> --relation-type "Hyperlink" --target-url "<PR URL>"` |
     | GITHUB | `Refs #<N>` | nothing more: the reference is the link |
     | LOCAL | `Story: <Story ID>` | nothing: no external object |

     Add the body line to an existing PR when it is missing (`gh pr edit <n> --body-file <file>`).
     Still missing after one retry → a non-blocking warning, shown in the closing block. Never remove a
     link someone else added.
   - **Open epic cycle only — log on the epic branch**, as a work-unit writer that touches only the
     story's own fragment:
     ```bash
     grep -qxF '.aire-docs/' .git/info/exclude || echo '.aire-docs/' >> .git/info/exclude
     git worktree add .aire-docs <epic-branch>      # already present: Step 8 item 1 applies
     # append the audit entry to .aire-docs/runtime-artifacts/stories/story-<N.M>/audit.md
     # (missing file: create it with the header of common/parallel-work-state.md Section 3.1,
     #  Workflow: ve-execute)
     git -C .aire-docs add runtime-artifacts/stories/story-<N.M>/audit.md
     git -C .aire-docs diff --name-only --cached | grep -v '^runtime-artifacts/stories/story-<N.M>/'   # must print nothing
     git -C .aire-docs commit -m "Audit: ve-execute Story <N.M>" -m "AIRE-Version: <N>"
     git -C .aire-docs pull --rebase && git -C .aire-docs push origin <epic-branch>
     git worktree remove .aire-docs
     ```
     A failed push is reported in the closing block; nothing is rolled back.
2. **Close the browser side**: close any tab this run opened that is still open.
3. **Print only this block:**

   ```markdown
   # Execution complete: <Story N.M | Bug | Enhancement> (<TICKET-ID>)

   **Environment**: <localhost | environment name> <URL>
   **Report**: <report path>, in the [TEST-REPORT] pull request <URL>
   **Linked to the pull request**: <Tracker ID> <linked | NOT linked — <reason>; link it by hand per common/tracker-sync.md Section 9.2>
   **Result**: <PASS | FAIL | BLOCKED>. <a> pass, <b> fail, <c> blocked, <m> manual-only of <total> test cases.

   **Next step:** Test the manual-only cases by hand, then decide with /ve-list-work Option B
   (`<N.M | TICKET-ID> approve` or `<N.M | TICKET-ID> reject`). Approve moves the story to
   Ready for Testing.
   **Failures:** read the report. For each one you confirm as a bug, use /raise-defect linked to
   <Story N.M | TICKET-ID>, with the title, description, severity, environment and discovery activity
   prepared in the report.
   ```

   Print the `Failures` line only when the report has at least one failure, and drop the manual-only
   part of the next step when there are none. On an archived epic, bug or enhancement, `/ve-list-work`
   has no role (it signs off only open cycles): the next step reads
   `**Next step:** Test the manual-only cases by hand. The cycle is archived, so the report is the record.`

Say nothing after it.

---

## Critical Rules

- **Code PR gate, both environments**: the item's own code PR (`[STORY]`, `[BUG]` or `[ENH]`) has
  merged into the Base Branch, read live with `gh pr view`. The tracker status is never read or checked
  for the gate. Never change a status.
- **One subagent per test case, one at a time.** Never run two at once: they share one Chrome.
- **Never sign in, type a secret, click into a browser dialog or a native window.** Those steps are
  the Verification Engineer's.
- **Every expected result is checked against what the page shows.** Never assume a result; a test
  case that cannot be run is Blocked, with its reason.
- **Text evidence only.** No screenshots saved to disk, no recordings.
- **Never raise a bug.** The report prepares the five `/raise-defect` fields; the Verification Engineer
  decides.
- **Never edit test steps, any test-plan file (`test-plan-summary.md` included), code or tests.**
  Only the report and, on an open epic cycle, the audit entry in the story's own fragment are written.
- **The report always goes through the story's own `[TEST-REPORT]` PR**, from the branch
  `test/<TICKET-ID>-<kebab-title>` (`common/branching-strategy.md` Section 7.6) — never the cycle's
  `[TEST]` PR — and the story or ticket is linked to it (`common/tracker-sync.md` Section 9.2). Never
  write a bug or enhancement branch, never attach the report to the ticket in its place, and write no
  audit entry for an archived cycle.
- **Never overwrite an earlier report, never edit an archive, never write the Base Branch directly.**
- **Never switch the working tree's branch, and never force-remove a worktree.**
- **The session email goes only into the audit entry**, never into the report (`common/audit-logging.md`
  Section 1).
