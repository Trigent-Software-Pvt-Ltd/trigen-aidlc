# Work-Item Template (Jira Story/Task/Bolt descriptions)

Canonical structure for **every AI-DLC work-item description** created during `/aidlc-verify` Phase 6
(Confluence & GitLab backends → Jira; Linear applies the same body to the Issue description).
The `task-creator` agent MUST build **both** the **grouping/Story** (the feature's user story, sourced
from the brief/PRD FR slice) **and** every **leaf Task** from this template — a one-line "sprint
grouping for X" is a defect. `/aidlc-verify` MUST pass the fields below to the agent.

> **Grouping vs leaf.** The **grouping** (Story) carries the *feature-level* user story (persona +
> feature capability + outcome), feature-level ACs referencing the FR ids, and business rules. Each
> **leaf** (Task) carries the *task-level* slice (its own behaviour, ACs, data contract). Both use the
> section order below; only the altitude differs. "Sprint" is a **label** (`aidlc:sprint`,
> `sprint-<n>`), never a thin description.

> **Format:** write the description as **Markdown** (`###` headings, `-` bullets, backtick `code`,
> `[text](url)` links) and create the item with **`contentFormat: "markdown"`** (Atlassian MCP
> `createJiraIssue`/`editJiraIssue`) or `acli ... --description-file <md>` where acli converts
> Markdown to ADF. **Never** wrap the whole description in an ADF `codeBlock` — it renders as
> monospaced pre-text. **Never** emit Jira wiki markup (`h3.`, `[text|url]`) under markdown.

## Section order (required unless marked optional)

1. `### Overview` — 2–3 sentences covering **what** this builds, **why** it is needed (the business need), and the **expected outcome / business value**. Tie it to the FR id(s) it delivers. *(synthesize from title + primary behaviour + epic context + the FR's business rationale — do not drop the "why" and "outcome")*
2. `### User Story` — `As <role/service/persona>, I need <capability> so that <reason>.` *(role from the Epic's target users; capability from the task; reason from the epic outcome)*
3. `### Scope` — bullets of in-scope behaviour *(from Behaviour + in-scope Rules)*
4. `### Out of Scope` — from Not in Scope *("None" if empty)*
5. `### Dependencies` — each dependency mapped to the **real work-tracker key**: `**Blocked by** <KEY> (<U0x-Tyy>) — <reason>` or `Non-blocking: <reason>` *("None" if independent)*. Also note any **shared terms / calculations / business rules** this story relies on, each linked to the single source (Business Rules / glossary) so the definition stays identical across the epic — see the **Consistency rule** below.
6. `### What to build` — `**Goal:** <one line>` then `**Implementation checklist (do all items):**` imperative bullets (ADD / IMPLEMENT / BUILD / EXPOSE / CONFIGURE / DOCUMENT / TEST …) derived from Behaviour + `files`
7. `### Technical notes` — hard constraints (Rules) + the applicable stack. **Every technical statement MUST carry an epistemic label** so confirmed requirements are never confused with AI suggestions — see **Epistemic labeling** below. `[ASSUMED]` items are reproduced **verbatim** and are **not** final until validated. *(optional — omit only if there are genuinely no technical notes)*
8. `### Design alignment` — **required for any UI-facing story.** Capture, from the referenced design/screen: the **UI behaviour** (what the user sees/does), **metric definitions** (what each number means), **exact labels / copy** (verbatim), **calculations / formulas** (inputs → output, rounding, units), and **expected interactions** (clicks, filters, sorts, drill-downs, empty/hover/disabled behaviour). Link the specific design artifact. Use the checklist in `design-alignment.md`. *(omit with "N/A — no UI" for pure backend items)*
9. `### APIs and interfaces` — endpoints/methods with request/response shapes from the Data Contract; for UI items list the endpoints **consumed**; "internal service, no HTTP" where applicable. Label each as `[FACT]` (defined in design/ADR/contract) or `[INFERRED]`/`[ASSUMED]` where the shape is not yet confirmed. *(required when the spec has a Data Contract; else optional)*
10. `### Acceptance criteria` — the spec's ACs grouped as `**AC 1 — <label>**`, `**AC 2 — …**`, each **independently testable** (no compound or ambiguous AC), with Given/When/Then bullets and **concrete values**; include request/response bodies where the Data Contract defines them; then sub-blocks:
   - `**Data Contract**` — typed fields *(when present)*
   - `**Edge cases & error handling**` — **required** whenever the story touches data, an API, or a form/UI. Cover, at minimum: missing / incomplete / null data, API failure & timeout, validation errors, empty result sets, and loading states. Each case states the expected, testable behaviour. *(from the Errors table, expanded; "N/A — none apply" only for trivially pure-compute items, with reason)*
   - `**UI States**` — loading / empty / error / success / disabled-permission *(UI items only)*
11. `### Non-functional requirements` — **required where relevant** (omit a line with "N/A — <reason>"): **security** (authz/authn, input handling), **tenant isolation** (data scoped to the tenant; cross-tenant access forbidden), **performance** (measurable target, e.g. p95 latency / payload size), **privacy** (PII handling, retention, masking), **audit** (what is logged, by whom, retention). State **measurable** criteria, not aspirations.
12. `### Verification steps` — numbered `Step 1..N`, concrete and runnable, derived from the ACs / sprint test scope. Include at least one step per **edge case** and per **NFR** criterion that is testable.
13. `### Definition of done` — the boilerplate below
14. `### References` — the deep-links below

### Epistemic labeling (confirmed vs AI-suggested)

A reader must be able to tell, at a glance, what is a **confirmed requirement** from what the AI
**suggested or assumed**. Label every technical statement, API shape, calculation, and NFR target:

- `[FACT]` — traceable to a validated source: the brief/PRD/FR, an approved ADR, the design, the Data
  Contract, or an existing code/API contract. Cite it (e.g. `[FACT] (ADR-004)`).
- `[INFERRED]` — reasonably derived from a `[FACT]` but not stated outright. Note what it was derived
  from.
- `[ASSUMED]` — an AI assumption with no confirmed source. **Not final.** Must be validated by a human
  before the story is built; collect these so they can be resolved at the review gate.

**Rule:** a technical decision is **not final** unless it is `[FACT]` (validated). `[ASSUMED]` items
block "ready for build" until confirmed or converted to `[FACT]`/`[INFERRED]`. Never silently promote
an assumption to a requirement.

### Consistency rule (shared terms, calculations, business rules)

Any term, metric, calculation, or business rule used by more than one story MUST resolve to a **single
source of truth** (the Business Rules page / glossary) and be stated **identically** everywhere it
appears. When a story introduces or depends on one, link that source rather than restating the
definition in prose — divergent copies across stories are a defect. If no shared source exists yet,
create the entry first, then reference it.

### Definition of done (boilerplate)

- Code merged to the feature branch; the PR description references this work item's key.
- Acceptance criteria demonstrated locally or via screen recording.
- Relevant Verify test case(s) executed; evidence linked in a work-item comment.
- No P0/P1 bugs open for this work item's scope.

### References (deep links, resolved from BackendContext / aidlc.config.yaml)

- **Feature:** `[<featureId> — <title>](<featureUrl>)`
- **Design:** `[Design](<designUrl>)` · `[ADRs](<adrsUrl>)`
- **Business Rules:** `[Business Rules](<businessRulesUrl>)` *(if the project has one)*
- **Task Spec:** `[<U0x-Tyy>](<taskSpecUrl>)`
- **Board:** `[<projectKey> board](<boardUrl>)`

## Source mapping (Task Spec → template)

| Template section | Task Spec source |
|---|---|
| Overview | `## Behaviour` intro + epic context + FR business rationale (what/why/outcome, synthesized) |
| User Story | epic target users + task title + epic outcome (synthesized) |
| Scope | `## Behaviour` + in-scope `## Rules` |
| Out of Scope | `## Not in Scope` |
| Dependencies | `dependencies` frontmatter / `## Dependencies` → mapped to work-item keys; shared terms → Business Rules/glossary links |
| What to build | Behaviour (goal) + `files` + Behaviour (checklist) |
| Technical notes | `## Rules` + `## Assumptions` (`[ASSUMED]` verbatim) + stack, **each epistemically labeled** |
| Design alignment | `## Design Alignment` (UI behaviour, metrics, labels, calculations, interactions) — UI items |
| APIs and interfaces | `## Data Contract` (labeled `[FACT]`/`[INFERRED]`/`[ASSUMED]`) |
| Acceptance criteria (+ sub-blocks) | `## Acceptance Criteria` + `## Data Contract` + `## Errors & Edge Cases` + `## UI States` |
| Non-functional requirements | `## NFRs` / Rules (security, tenant isolation, performance, privacy, audit — measurable) |
| Verification steps | derived from ACs + edge cases + testable NFRs + the epic's sprint `## Test Scope` |
| Definition of done | boilerplate |
| References | fixed deep-links |

**Fidelity rule:** preserve concrete values, tables, request/response bodies, and `[ASSUMED]` items
**verbatim** — never summarize them away. Use the spec's real `## Acceptance Criteria`; do not
re-synthesize ACs from Behaviour when the spec provides them.

## Labels (per leaf work item)

Apply this configurable set (from `workItemTemplate.labels` in `aidlc.config.yaml`):

```
aidlc, NoQA, <leafType>, <featureId>, <productSlug>, <layer>, <epicId>, sprint-<n>
```

- `NoQA` = standing convention label (literal; remove it from `workItemTemplate.labels` to drop it, or gate it on the team's QA policy)
- `<leafType>` = `story` | `task` | `bolt` (matches `jira.issueTypes.leaf`, lower-cased)
- `<featureId>` = e.g. `FI-0001`
- `<productSlug>` = e.g. `bench-resource-tracker`
- `<layer>` = `backend` | `frontend` | `fullstack` | `platform` — **derived per ticket** from its own `files`/`behaviour` (API/DB/service files → `backend`; UI/component/page files → `frontend`; both → `fullstack`; infra/IaC → `platform`). Falls back to the sprint type when the task's own signal is ambiguous.
- `<epicId>` = e.g. `U01`
- `sprint-<n>` = sprint grouping number

Literal tokens (e.g. `aidlc`, `NoQA`) are applied verbatim; `<angle-bracket>` tokens are resolved per item. Epics keep `aidlc:epic`, `aidlc:designed`, `<featureId>`, `<productSlug>`.

## Estimation (per leaf work item)

Set the estimate from the task's Fibonacci `size`, per `workItemTemplate.estimation`:

- `mode: points` — write **Story Points** only (`story_points_field`, default `customfield_10016`).
- `mode: hours` — write **Original Estimate** only (`timetracking.originalEstimate`), converting `size` via `pointsToHours`.
- `mode: both` (default) — write **both** Story Points and Original Estimate.

Default `pointsToHours`: `1→2h, 2→4h, 3→8h, 5→16h, 8→24h, 13→40h`. Story Points remain the source of truth; hours are a derived convenience. If neither field is configured/available, log a LOW warning and continue (estimation is non-blocking).

## Toggle & backward compatibility

`workItemTemplate.enabled: false` restores the legacy minimal description (Behaviour + AC + link).
Re-running transfer over existing items updates descriptions in place (idempotent) rather than
duplicating.
