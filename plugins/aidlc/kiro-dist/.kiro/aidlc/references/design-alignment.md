# Design Alignment (HTML / UI design → story)

When a story delivers something a user sees, the story must capture what the **design** actually
specifies — not a paraphrase. Use this checklist to extract the UI contract from an HTML mockup,
Figma, or screenshot into the story's `### Design alignment` block, and to review whether an existing
story matches its design.

> Scope note: for a single-story review, verify that the story captures the behaviour of **its** part
> of the design. Full requirement coverage across the whole screen is assessed when stories are
> generated for the complete scope — say so rather than implying the one story covers everything.

## Extract these from the design

1. **Screen / component reference** — link the exact artifact (file, frame, or section) the story
   implements. One story usually maps to one region of a screen.
2. **UI behaviour** — what the user sees on load and what changes as they act. Describe observable
   behaviour, not implementation.
3. **Metric definitions** — for every number/KPI shown: what it means, its unit, its time window, and
   its source. An unlabeled metric is a defect — a reader must know *what* the number is.
4. **Labels & copy** — capture visible text **verbatim** (headings, column names, button text, tooltip
   text, empty-state text). Pin exact strings so build and QA match the design.
5. **Calculations / formulas** — inputs → output, with rounding, precision, units, and currency/locale
   rules. Example: `utilization = billable_hours / available_hours`, shown as a whole-number percent,
   rounded half-up. Label each `[FACT]` (from design/business rules) or `[ASSUMED]` if you inferred it.
6. **Interactions** — clicks, filters, sorts, pagination, drill-downs, hovers, selection, and what each
   does. Include keyboard/disabled/permission-gated variants where shown.
7. **States** — loading, empty/no-data, partial-data, error, success, and disabled (no permission).
   Map each to the design's treatment (skeleton, message text, retry affordance).
8. **Responsive / accessibility cues** — breakpoints, truncation, and a11y affordances if the design
   shows them (or note "not specified in design").

## Turn each into testable AC + verification
Every captured item should become an acceptance criterion with concrete values and a verification step.
A label becomes "the heading reads exactly `…`"; a formula becomes a worked example with inputs and the
expected displayed value; an interaction becomes a Given/When/Then.

## Flag, don't invent
Where the design is silent (a metric with no definition, a state with no treatment, a formula not
given), record it as `[ASSUMED]` with your best interpretation **and** raise it as an open question for
the designer/PO — do not present the guess as settled. Divergent definitions of the same metric/label
across stories must be reconciled to the single Business Rules/glossary source (see the consistency
rule in `work-item-template.md`).
