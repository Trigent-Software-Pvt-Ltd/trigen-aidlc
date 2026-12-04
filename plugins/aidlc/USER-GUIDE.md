# AI-DLC — User Guide

A practical guide to the AI-Driven Development Lifecycle (AI-DLC) as implemented in this plugin.
It takes an idea from a one-line intent all the way to reviewed, merged code — with a human
approving at every gate, and with the discipline (test-first, evidence, governance) baked into the
workflow rather than left to memory.

If you only read one thing: **run `/aidlc-init` once, then move through the phases in order
(Intent → Elaborate → Design → Verify → Sprint → Review). Nothing is written to Jira, Confluence,
GitLab, or Linear until you approve it.**

---

## 1. What AI-DLC is

AI-DLC is a spec-driven lifecycle. Instead of jumping from a prompt straight to code, it builds a
thin, auditable chain of artifacts — a Feature, its Epics and Stories, a design with decisions
recorded as ADRs, task specifications, then test-first implementation and review. Each step is small,
reviewable, and traceable back to the business intent.

Three ideas run through all of it:

- **Draft → approve → publish.** The agent drafts; you approve; only then is anything written to a
  shared system. This gate is never skipped.
- **Ceremony gears.** The same steps run whether the work is tiny or large; only the *volume* of
  output scales. You choose `quick`, `standard`, or `deep`.
- **Evidence over assertion.** "Done" means tests were executed and passed, with the output captured —
  not "should work".

### Terminology (Jira-aligned)

```
Feature   (top-level goal / initiative)      label aidlc:feature
└── Epic  (self-contained work area)          label aidlc:epic
    └── Sprint (grouping of work)             label aidlc:sprint
        └── Story / Task (implementation item)
```

---

## 2. The lifecycle at a glance

| Phase | Command | You give it | You get back |
|-------|---------|-------------|--------------|
| **Configure** | `/aidlc-init` | Your Jira/Confluence/GitLab/Linear details | `aidlc.config.yaml`, optional Constitution + Sprint-0 readiness |
| **Intent** | `/aidlc-intent` | The goal in plain language | A Feature brief / PRD with risks, NFRs, measurable outcomes |
| **Elaborate** | `/aidlc-elaborate` | An approved Feature | Epics + Stories + proposed Sprint groupings |
| **Design** | `/aidlc-design` | Approved Epics | Design document, ADRs, Task Specifications |
| **Verify** | `/aidlc-verify` | The design + specs | Readiness/coherence check, then transfer to Jira |
| **Sprint** | `/aidlc-sprint` | A Jira ticket (e.g. `QI-157`) | Test-first implementation + a PR/MR with evidence |
| **Review** | `/aidlc-review` | A PR/MR or the docs | Two-stage review (spec then quality) with a verdict |

Supporting skills you can call any time:

- `/aidlc-tdd` — the red → green → refactor loop for one behaviour, with captured evidence.
- `/aidlc-debug` — systematic debugging: reproduce, localize, fix the root cause, add a regression test.
- `/aidlc-verify-completion` — the "is this actually done?" gate before you call work complete.
- `/aidlc-refactor` — test-first cleanup of existing code that preserves behaviour.
- `/aidlc-progress` — a confidence/risk/progress snapshot for a Feature or project.
- `/aidlc-retro` — a session retrospective that drafts improvements to the agent's own rules.
- `/aidlc-help` — explains the methodology and the available commands.

You don't have to use every phase every time. For a small change, `quick` gear folds
Elaborate/Design/Verify into the brief and you go almost straight to build.

---

## 3. Getting started

### Step 1 — Configure once

Run `/aidlc-init`. It asks a few questions and writes `aidlc.config.yaml` to your project root. Every
other skill reads that file, so nothing about your organisation is hardcoded. During init you can also:

- scaffold a **Constitution** — a one-page, versioned statement of the principles and constraints your
  Features are checked against;
- run a **Sprint-0 readiness** check — project type, repo/architecture context, who owns approvals,
  integration readiness, and baseline quality/release gates;
- set your **ceremony gear** default (see below).

### Step 2 — Pick your ceremony gear

Set `ceremony.default` in `aidlc.config.yaml`:

- **quick** — brief → build. Elaborate/Design/Verify fold into the brief. For trivial/internal work.
- **standard** — all steps run, each producing a compact, single-feature output. The default.
- **deep** — the full governed flow: multi-section Intent, Epics, domain model + ADRs, full verify.

It's a one-way ratchet: any phase may *upgrade* the gear if hidden complexity surfaces, never downgrade
silently. You can also choose a gear per feature at the start of `/aidlc-intent`.

### Step 3 — Choose a backend

AI-DLC works with **GitLab** (markdown docs in a repo), **Linear** (native projects/issues), or
**Confluence + Jira** (pages + issues). Set `backend.default`. Later skills detect the backend from the
artifacts automatically.

---

## 4. Walking through a feature

A typical `standard`-gear run:

1. **`/aidlc-intent`** — Describe the goal. The agent drafts a Feature brief: the problem, who it's
   for, the expected outcome, risks, non-functional requirements, and how success is measured. You
   iterate with it until it's right, then approve. *(Draft → approve → publish: nothing is written
   until you say so.)*

2. **`/aidlc-elaborate`** — The agent decomposes the approved Feature into one Epic (or a few, only if
   the work is genuinely independent, large, and parallelisable) with Stories and a proposed Sprint
   plan. It keeps the output lean and human-readable.

3. **`/aidlc-design`** — The agent produces the design document, records key decisions as ADRs, and
   writes **Task Specifications** — the precise, testable unit each Story breaks into. It self-checks
   every spec against the story-quality rubric (see §6) before moving on.

4. **`/aidlc-verify`** — A readiness and coherence check across the whole set. When it passes and you
   approve, it transfers the hierarchy to Jira: Feature → Epic → Sprint → Story/Task, each built from
   the rich work-item template with labels and estimates.

5. **`/aidlc-sprint QI-123`** — Point it at a Jira ticket. It fetches the ticket, gathers codebase
   context, plans test-first, implements with the red → green → refactor loop, runs the suite, and
   opens a PR/MR with an evidence pack. It pauses for your approval before any push, PR, or status
   change.

6. **`/aidlc-review`** — Two explicit verdicts, run as separate stages: **spec compliance** (does it do
   what the Story asked?) then **engineering quality** (is it well built?). It requires the PR evidence
   pack and scales review depth to the risk.

At every hand-off you're the approver. The agent never promotes its own work past a gate.

---

## 5. Governance and guardrails

AI-DLC carries a set of load-bearing rules and can *enforce* them, not just suggest them:

- **draft → approve → publish** before any write to a shared system;
- **no secrets** in artifacts, tickets, commits, or pages;
- **EARS acceptance criteria** (WHEN/IF/WHILE … THE SYSTEM SHALL …) that are testable;
- **risk-based governance** — HIGH-risk changes draw a specialist review and an ADR; a readiness or
  confidence score never overrides a failed mandatory security/compliance gate;
- **verify before done** — an unexecuted test is `NOT RUN`, never a pass.

There are two governance modes (set in `aidlc.config.yaml`):

- **advisory** (default) — the rules are applied as guidance; per-gate behaviour is configurable.
- **enforced** — protected gates are forced to block and approvals are action-bound: a generic "yes"
  cannot authorise an unspecified write; the approval is tied to the exact operation, is single-use,
  and expires.

In the Claude Code surface these run as hooks that can actually block a tool call. (On Cursor and Kiro
the same rules travel as always-on guidance — see §7.)

---

## 6. Writing good stories

Story quality is where AI-DLC earns its trust, so the template enforces structure and there's a scored
rubric for reviewing stories (new or existing). Every work-item carries, at the right altitude:

1. **Overview** — what, why, and the expected business outcome, tied to the requirement id.
2. **User story** — role / capability / reason.
3. **Scope / out of scope.**
4. **Dependencies & consistency** — real work-tracker keys; shared terms, calculations, and business
   rules resolve to one source and read identically across the epic.
5. **Technical notes** — every technical claim labelled `[FACT]` (validated — cite the ADR/FR),
   `[INFERRED]` (derived), or `[ASSUMED]` (an AI/BA default, **not final** until a human signs it off).
6. **Design alignment** (UI stories) — UI behaviour, metric definitions, exact labels, calculations,
   and interactions taken from the design.
7. **APIs / data contract.**
8. **Acceptance criteria** — each independently testable, with concrete values.
9. **Edge cases & error handling** — missing/incomplete data, API failure, validation errors, empty
   and loading states.
10. **Non-functional requirements** — security, tenant isolation, performance, privacy, audit, with
    measurable criteria.
11. **Verification steps** and **definition of done.**

To review or revise stories against this standard, run `/aidlc-review` on them — it scores all eight
rubric dimensions (PASS / PARTIAL / FAIL) and returns concrete fixes. The rubric lives in
`references/story-quality-rubric.md`; the UI extraction checklist in `references/design-alignment.md`.

---

## 7. Three surfaces: Claude, Cursor, Kiro

The same AI-DLC approach runs on three tools, from one source of truth (this plugin):

- **Claude Code** — the full experience: slash-command skills, sub-agents, and enforcing hooks.
- **Cursor** — the lifecycle and skills mirrored as `.cursor/rules/*.mdc`; guardrails travel as
  always-on guidance (Cursor has no hook runtime, so enforcement there is instructional).
- **AWS Kiro** — a generated port under `kiro-dist/.kiro/`: the skills become Kiro Agent Skills
  (`/aidlc-*` slash commands), the lifecycle gate and guardrails become steering files, references and
  sub-agent playbooks ship alongside, and backends connect over MCP. The `aidlc-sprint` skill is
  authored natively for Kiro to take a Jira ticket and implement it test-first (fetch over the
  Atlassian MCP → plan → red/green → verify → PR). See `kiro-dist/README.md` to install it.

The Kiro port is regenerated from the plugin with `tools/build-kiro.py` and checked with
`tools/verify-kiro.sh`, so all three stay in sync.

---

## 8. Command reference

| Command | Use it when |
|---------|-------------|
| `/aidlc-init` | First-time setup; writing `aidlc.config.yaml`, Constitution, Sprint-0 readiness |
| `/aidlc-intent` | Capturing or refining a Feature / initiative |
| `/aidlc-elaborate` | Breaking an approved Feature into Epics, Stories, Sprints |
| `/aidlc-design` | Domain/logical design, ADRs, Task Specifications |
| `/aidlc-verify` | Readiness + coherence check, then transfer to Jira |
| `/aidlc-sprint` | Implementing a specific ticket, test-first, to a PR/MR |
| `/aidlc-review` | Peer-reviewing a PR/MR or the AI-DLC documents |
| `/aidlc-tdd` | Building one behaviour test-first with evidence |
| `/aidlc-debug` | Diagnosing a bug / failing test to root cause |
| `/aidlc-verify-completion` | Confirming work is genuinely done before sign-off |
| `/aidlc-refactor` | Behaviour-preserving cleanup of existing code |
| `/aidlc-progress` | A confidence/risk/progress snapshot |
| `/aidlc-retro` | A retrospective that drafts improvements to the agent's rules |
| `/aidlc-help` | Explaining the methodology and commands |

---

## 9. Good habits

- **Start at Intent, not at code.** The upfront artifacts are what make the build fast and the result
  traceable.
- **Approve deliberately at each gate.** The agent waits for you on purpose.
- **Treat `[ASSUMED]` as a to-do.** If a story has assumptions, resolve them before build — they are
  flagged exactly so they don't slip through as facts.
- **Let "done" mean tested.** Ask for the executed test output; the verification gate exists to stop
  false greens.
- **Match the gear to the work.** Don't run `deep` for a two-line change, or `quick` for something
  risky.

---

*AI-DLC plugin. Run `/aidlc-help` inside Claude Code or Cursor for an in-session overview, and see
`CHANGELOG.md` for what's changed between versions.*
