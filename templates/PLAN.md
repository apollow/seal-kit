# PLAN (builder fills this, ≤ 1 page, then prints PLAN_READY and stops)

## Design in plain words
≤ 5 lines.

## How each FIXED item is enforced
| # | Invariant | Mechanism (code, permission or test, not a promise) |
|---|---|---|
| 1 | Separation of duties | |
| 2 | Recommender and worker cannot write auditor, pin, switches, approvals | |
| … | | |
| 14 | Deletion is a fix too | |

## Modules shipped first, and why
Small and real beats broad and shallow.

## Decision → field map
Every output the owner reads, and the decision each field serves.

## Tests that prove DONE
One line each, mapped to the DONE list.

## Where I disagree with the contract
And why.

## Open questions
At most five.
