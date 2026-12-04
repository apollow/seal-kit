<CHECK-NAME>

# Contract for a new check: <one-line rule>

Status: PROPOSED | ACCEPTED <date> | SEALED <date, hash>. Seal piece (Evaluation).
Written by the owner, or by a fresh session given only this file. Never by a session that changes the work it judges.
The owner runs the fixture, then seals it. No session edits the check or its fixture after that.

## The rule (one sentence)
What must be true, measured on what the product actually reads. Describe the failure, never the fix.
Quote the failure the way the owner saw it.

## W · Will-be
- A results file: one entry per item, verdict PASS | FAIL | NOT_APPLICABLE. Never PASS when nothing was measured.
- A small picture or table of the worst cases (for the owner's eye).

## I · Inputs
- Only what the product reads.
- Any marks the check needs, placed by the owner's hand.

## N · Needs
- The fixture below, made by the owner's hand.
- First rung: one item. Others join only once the owner marks them.

## B · Boundaries
- Reads only. Writes only its own outputs.
- Says nothing about how to fix a failure.

## D · Done-when (how the check itself is accepted)
- The measure, in plain words, and its bar. The bar is set from the fixture, not guessed.
- Two-sided fixture, in a folder only the owner writes:
  - planted FAIL: a real case the owner's eye fails.
  - planted PASS: a case the owner has watched and signed. No loop picks or makes it.
- The check passes the planted pass and fails the planted fail, or it judges nothing.

## D · Detect-fail
- No mark for an item → NOT_APPLICABLE, never PASS.
- Fixture verdicts wrong → FAILED:FIXTURE_MISMATCH, refuse to judge.
- Seal mismatch → refuse to run.

## What a PASS does not prove
List the failures this check cannot see. They stay with the owner's eye until each has its own check.

## After sealing
Re-score every item once as the new baseline, in its own step, before any trial uses the check.
