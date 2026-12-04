# Story Quality Rubric

A scored checklist for AI-DLC user stories (grouping/Story and leaf Task). Use it two ways:
- **Generation self-check** — `/aidlc-elaborate` and `/aidlc-design` run it before proposing stories.
- **Review / revision** — `/aidlc-review` runs it against existing stories and returns a verdict with
  specific fixes, so already-written stories can be brought up to standard.

Score each dimension **PASS / PARTIAL / FAIL** with a one-line reason and, for anything not PASS, the
concrete fix. A story is **Ready** only when every applicable dimension is PASS (or justified N/A).

| # | Dimension | PASS when… | Common failures to flag |
|---|-----------|------------|-------------------------|
| 1 | **Structure & completeness** | Follows `work-item-template.md` section order; carries what both **developers** (what to build, APIs, technical notes) and **testers** (ACs, verification steps, edge cases) need. | Missing sections; a "sprint grouping for X" one-liner; no verification steps. |
| 2 | **Business context** | Overview states **what / why / expected outcome** and ties to the FR id(s). | "Why" or outcome missing; no link to the business need. |
| 3 | **Acceptance criteria** | Each AC is **independently testable**, specific, with concrete values (Given/When/Then or EARS). | Compound/ambiguous AC; "works correctly"; no concrete values. |
| 4 | **Technical honesty** | Every technical claim labeled `[FACT]`/`[INFERRED]`/`[ASSUMED]`; decisions final only when `[FACT]` (validated); assumptions listed for sign-off. | AI suggestions presented as settled requirements; unlabeled API shapes; assumptions buried. |
| 5 | **Design alignment** (UI) | Captures UI behaviour, **metric definitions**, exact **labels**, **calculations/formulas**, and **interactions** from the referenced design (`design-alignment.md`). | Vague "show the chart"; undefined metrics; label text not pinned; formula omitted. |
| 6 | **Edge cases & error handling** | Covers missing/incomplete data, API failure & timeout, validation errors, empty sets, and loading states, each with expected behaviour. | Happy-path only; no failure behaviour; no loading/empty states for UI. |
| 7 | **Dependencies & consistency** | Story relationships documented with real keys; shared terms/calcs/rules link one source and read identically across the epic. | Hidden dependencies; a metric defined differently in two stories; restated-not-linked rules. |
| 8 | **Non-functional requirements** | Security, tenant isolation, performance, privacy, audit stated **with measurable criteria** where relevant (or N/A + reason). | NFRs absent on data/multi-tenant stories; "must be fast" with no number. |

## Verdict
- **Ready** — all applicable dimensions PASS.
- **Revise** — any PARTIAL/FAIL; return the per-dimension fixes. Do not transfer to Jira or start build
  until revised. `[ASSUMED]` items (dimension 4) must be resolved or explicitly accepted by a human first.

## Scaling (ceremony gear)
- **Quick:** dimensions 1–3 + 6.
- **Standard:** 1–7 (8 where the story is data/multi-tenant/perf-sensitive).
- **Deep:** all 8, with measurable NFR targets and full design-alignment coverage.

> **Reviewer ≠ approver.** The rubric produces findings and a recommended verdict; a human owns the
> decision to accept, revise, or waive. Never auto-promote `[ASSUMED]` to `[FACT]`.
