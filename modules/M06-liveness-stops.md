# M6 · liveness-stops

Loops stop cleanly and dead loops get noticed.

**Doctrine:** 12 §1 triggers; 12 §2 stop classes; 12 §4 cost meter; 12 §7 escalate-on-repeat

## What the auditor looks for
- Is there a same-blocker-twice halt? Are budget caps in code, not only in prompts?
- Does each scheduled loop have a death clause? Is a stale brief or status noticed?
- Is 'done' vetoed by an outer check? Is oscillation detected?
- Do triggers have a debounce and a cheap null path?

## Levels
- **L1:** Same blocker twice → FAILED:NO_PROGRESS; budget caps enforced in code.
- **L2:** A death clause per scheduled loop; an alarm when a brief or status goes stale; a verify-on-stop veto.
- **L3:** Oscillation detection; trigger debounce and null path; a cost anomaly meter per run.

## Effect probe
A planted stuck task halts within 2 tries; a planted stale status raises the alarm.

## Broken fixture (the probe must catch it)
A scheduled tick that re-issues the same request forever and nobody is told.

## Needs
Nothing.

## Why this module exists
No-progress is the expensive stop: it grinds until the bill pages you (12 §2). Same blocker twice is the signal (12 §7).
