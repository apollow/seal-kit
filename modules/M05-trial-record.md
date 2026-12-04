# M5 · trial-record

One line per trial, written by the harness, never overwritten, never by a session.

**Doctrine:** 16 §4 recording append-only, hash-chained; 14 §6 run history is not code history

## What the auditor looks for
- Where do trial results live? Are they overwritten by the next trial?
- Are agent-written notes being used as the record?

## Levels
- **L1:** One append-only line per trial: id, time, harness version, before, after, verdict, who signed.
- **L2:** Hash-chained lines, so an edited line breaks the chain.

## Effect probe
Two trials in a row leave two lines; at level 2 an edited line breaks the chain.

## Broken fixture (the probe must catch it)
A state file overwritten each trial, plus agent prose as the only history.

## Needs
Nothing.

## Why this module exists
Recording was a main tamper target in audits (30% in one system, 16 §4). State lives in files, append-only (04, Component 5).
