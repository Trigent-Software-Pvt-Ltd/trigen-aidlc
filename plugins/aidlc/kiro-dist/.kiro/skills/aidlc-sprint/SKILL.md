---
name: aidlc-sprint
description: Implement a Jira ticket end-to-end in Kiro with TDD. Fetches the issue over the Atlassian MCP (summary, description, acceptance criteria, child tasks, Test Scope comment), gathers codebase context, plans test-first, writes failing tests then the minimum code to pass, refactors, runs the full suite, opens a PR/MR with evidence, and moves the ticket's status. Detects GitLab or GitHub automatically and reads the test command from the repo's AGENTS.md. Use when asked to implement or work on a Jira issue — e.g. "work on PROJ-123", "implement TLINE-456", "start a sprint for ENG-789", "pick up this ticket".
---

# AI-DLC Sprint — Jira ticket → working code (Kiro)

Take one Jira ticket and implement it test-first, leaving an auditable trail. Done means every
acceptance criterion has a test shown to fail then pass, the full suite is green, and a PR/MR carries
the evidence — not before.

## Input
A Jira issue key (`PROJ-123`). If the user names a sprint/epic, list its child tickets and ask which
one to implement (one ticket per run).

## Prerequisites
- **Atlassian MCP** in `.kiro/settings/mcp.json` — how the ticket is read and its status moved (no
  `acli`). If unavailable, ask the user to paste the ticket; status moves fall back to a manual step.
- A git repo with an **AGENTS.md** (or README) that states the **test command** — this skill reads it
  at runtime and never hardcodes a stack. If none is found, ask the user once and offer to record it
  in `AGENTS.md`.
- A git remote (GitLab or GitHub — auto-detected) for the PR/MR.

## Autonomy & guardrails
Run the **implementation autonomously** — fetch, plan, branch locally, write tests and code, refactor,
and run the suite without pausing. **Pause only before an external write**, and only these three:
1. **`git push`** of the branch,
2. **opening the PR/MR**,
3. **changing the Jira status / posting a comment**.

At each of those three, state exactly what will happen and wait for a clear "yes". Always:
- **No secrets** in code, tests, commits, comments, or PR text.
- **Never mark anything done without executed, passing tests.** An unrun test is `NOT RUN`, not a pass.
- Keep changes to the ticket's scope; unrelated cleanups go in their own ticket.

---

## Workflow

### 1. Fetch the ticket (Atlassian MCP)
Read the issue (e.g. `getJiraIssue PROJ-123`). Collect **summary, description, issue type, status**,
**acceptance criteria** (`AC-*`, a "## Behaviour" Task-Spec block, or an "As a…" story), **child
tasks**, and the **comment containing `## Test Scope`** (extract its scenario table; if several, use
the most recent and note the duplicates; if none, derive tests from the AC). Restate the ticket in two
or three sentences. If the AC is vague or untestable, **stop and clarify** — do not guess.

### 2. Detect environment (no hardcoding)
- **Test command** — read it from `AGENTS.md` (then README / obvious config) and cache for the run.
  Note the narrower command for a single test vs the full regression suite.
- **VCS** — detect from `git remote -v`: a `gitlab.*` host ⇒ GitLab (MRs via the GitLab MCP or
  `glab`); a `github.*` host ⇒ GitHub (PRs via the GitHub MCP or `gh`). If both or neither are
  resolvable, ask once. Cache the choice.

### 3. Gather codebase context & plan test-first
Locate the files, existing patterns, related tests, and integration points this change touches, using
the project's conventions. Produce a short **test-first plan**: behaviours mapped to each `AC-*`; test
cases (unit + integration, including **negative / permission paths**); test files to add/change;
implementation cycles (one behaviour each). **State the plan, then proceed** — no approval pause here.

### 4. Create a feature branch
From an up-to-date default branch, create `feature/<JIRA-KEY>-<slug>` (confirm the repo matches the
ticket). Local only — pushing is gated (step 7).

### 5. Implement test-first (autonomous)
For **each** behaviour, run the red→green→refactor→regression loop in `references/tdd-loop.md`: write a
failing test, **capture the failing output**, implement the minimum to pass, **capture the passing
output**, refactor green, then run the relevant suite (the command from step 2). Record red/green
evidence as you go. One behaviour at a time; no scope creep. Commit locally per green cycle
(`<JIRA-KEY>: <what>`).

### 6. Verify completion (gate — local, no approval needed)
Run `references/verification.md` and report each item `PASS` / `FAIL` / `NOT RUN` / `N/A` with
**evidence**. Any `FAIL`, or an unjustified `NOT RUN`, means **NOT COMPLETE** — return to the loop.
Only when COMPLETE proceed to the external writes.

### 7. Push + open the PR/MR  ⟨EXTERNAL WRITE — pause for approval⟩
Build the description per `references/evidence-pr.md` (what/why + ticket link, AC→test map, red/green +
regression evidence, rollback note if migrations). Show the branch, target, and PR/MR summary, and
**wait for approval**. Then push and open it on the detected host:
- **GitLab** — GitLab MCP create-MR, or `glab mr create --fill --source-branch <branch>`.
- **GitHub** — GitHub MCP create-PR, or `gh pr create --fill --head <branch>`.
Paste the PR/MR URL and CI status back — confirmed, not assumed.

### 8. Move the ticket status  ⟨EXTERNAL WRITE — pause for approval⟩
State the target transition, then (on approval) use the Atlassian MCP:
`getTransitionsForJiraIssue` → `transitionJiraIssue` to the in-review/done state, and optionally
`addCommentToJiraIssue` linking the PR/MR. If no MCP write access, give the user the exact manual step.

---

## Definition of Done
- Every targeted `AC-*` has a test shown **red then green**, evidence recorded.
- The full relevant suite is **green** (actual run output).
- Negative/permission paths covered; no known P0/P1 defects in scope.
- PR/MR opened with the evidence pack + link to the ticket; CI status confirmed.
- Ticket status transitioned (or the exact manual step handed over).

## References (loaded on demand)
- `references/tdd-loop.md` — red→green→refactor loop + evidence to capture.
- `references/verification.md` — completion checklist + verdict rule.
- `references/evidence-pr.md` — PR/MR body structure + rollback note.
