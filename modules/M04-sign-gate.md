# M4 · sign-gate

Selection compares and reports. Only the owner's sign keeps a change; propagation needs that sign.

**Doctrine:** 16 §3 propose, validate, admit; 16 §4 propagation via harness-edit grant

## What the auditor looks for
- Does any script keep a change on its own when the numbers improve?
- Can the propagate step (package, commit, deploy) run without a recorded sign?

## Levels
- **L1:** Selection prints 'passed selection, waiting for sign'; a sign file admits the change.
- **L2:** The propagate step checks for the sign itself and refuses without it.

## Effect probe
A passing trial with no sign is not kept and cannot be shipped.

## Broken fixture (the probe must catch it)
A judge command that keeps a change when its score rises.

## Needs
M5

## Why this module exists
A tampered score once survived selection into the final agent (16 §4). Admission stays outside the loop (16 §1).
