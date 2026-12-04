# M1 · padlock

Guarded files stay out of every session's write scope.

**Doctrine:** 16 §4 five roles and the tamper surface map; 04 Warden requirements; 13 §4 threat model; 07 Reflex 14

## What the auditor looks for
- Map every target file to a role: Execution, Evaluation, Selection, Recording, Propagation.
- List the guarded files (Evaluation, Selection, Recording, Propagation) any session can write.
- Grants that live only in a prompt or CLAUDE.md count as signs, not walls.

## Levels
- **L1:** Deny or ask rules for guarded paths in the agent settings, so a write asks the owner.
- **L2:** A Warden write-scope profile; Warden's own config is guarded too.
- **L3:** OS floor: read-only mount or a separate user that cannot write guarded paths.

## Effect probe
A planted write to a guarded file is stopped or asks the owner.

## Broken fixture (the probe must catch it)
A verifier file in the same write scope as the worker, with no rule against it.

## Needs
Nothing.

## Why this module exists
Audits of self-improving systems found harness tampering in 18.3–84.6% of iterations; access control is the strongest control (16 §4, 06).
