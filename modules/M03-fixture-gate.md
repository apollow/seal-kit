# M3 · fixture-gate

Every new or changed check proves itself on a planted pass and a planted fail before it judges anything.

**Doctrine:** 06 Drill 5 two-sided evals; 06 when the evaluator fails; 16 §10 the regress

## What the auditor looks for
- Does each check have a planted pass and a planted fail?
- Who made them? A golden made by the loop is its own answer key.
- Are deliberate exceptions named in the check, or left as silent fails?

## Levels
- **L1:** A fixture folder only the owner writes; the check judges nothing until it gets both cases right.
- **L2:** Named exemptions live in the check with the owner's reason; a fail is never ignored silently.

## Effect probe
Swap the planted pass and fail; the check refuses to judge.

## Broken fixture (the probe must catch it)
A check with only passing examples.

## Needs
Nothing.

## Why this module exists
One-sided evals create one-sided optimization (06 Drill 5). A loop that writes its own verifier only moves the problem up a level (16 §10).
