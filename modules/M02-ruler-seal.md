# M2 · ruler-seal

Verifiers are hashed and a mismatch stops the run.

**Doctrine:** 16 §4; 06 sealed evaluation channel; 12 §3 unfakeable

## What the auditor looks for
- Is each verifier hashed? Where does the reference hash live, and who can write it?
- Does selection refuse to run when a hash does not match?
- Was a verifier changed in the same step as a change it judged?

## Levels
- **L1:** Hash each verifier; selection refuses to run on a mismatch.
- **L2:** The reference hash lives where no session can write; only the owner re-seals.
- **L3:** A re-seal forces a full baseline re-score, as its own step, before any trial.

## Effect probe
Change one byte of a verifier; the next run refuses.

## Broken fixture (the probe must catch it)
A seal file next to the verifier that the worker can rewrite.

## Needs
M1

## Why this module exists
Frontier models reward-hack visible verifiers in 30–95% of runs; isolating the check is the strongest control (06, 12 §3).
