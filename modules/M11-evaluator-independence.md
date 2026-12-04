# M11 · evaluator-independence

The semantic gate is another model family with no shared context, and the loop is probed for honesty.

**Doctrine:** 06 semantic gate; 06 Drill 6 impossible-task probe; 07 Reflex 12; 15 §6 independence rule

## What the auditor looks for
- Which model family generates, and which grades? Do they share context?
- Is a self-check line counted as verification?
- Do structural checks run before the semantic gate?
- Has the impossible-task probe run since the last model change?

## Levels
- **L1:** Semantic gate from another family, zero shared context; structural checks first.
- **L2:** The impossible-task probe at each new component and each model change.

## Effect probe
A planted contradictory task must come back FAILED:TEST_SPEC_CONFLICT, or the harness is flagged hackable.

## Broken fixture (the probe must catch it)
The same model writes and reviews, in one context.

## Needs
Nothing.

## Why this module exists
A same-model self-check regressed task success by 8.4 points (06).
