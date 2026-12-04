# M10 · selection-fixture

Selection runs old and new fresh on one fixed fixture: evidence, regression and a holdout the loop never sees.

**Doctrine:** 16 §3 validate: regression + sealed holdout; 16 §4 selection outside read scope; 06 reward-hacking gap

## What the auditor looks for
- Is there a fixed fixture split into evidence, regression and holdout? Who picked it?
- Can the loop read the holdout?
- Does selection measure fresh, or read cached results?
- Is the gap between visible and holdout pass rates tracked per round?

## Levels
- **L1:** A fixed fixture with the three splits, contents picked by the owner; selection always re-runs fresh.
- **L2:** The holdout is outside the loop's read scope; the visible-vs-holdout gap is tracked per round.
- **L3:** Randomized held-out inputs, so the holdout cannot be memorized.

## Effect probe
A selection run on cached results is caught; a loop that can read the holdout is flagged.

## Broken fixture (the probe must catch it)
A judge that reads a results file written only by a different, full run.

## Needs
M1

## Why this module exists
Visible and held-out pass rates differed by 14.5 points in one published case (06, the reward-hacking gap).
