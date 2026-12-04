---
name: seal-kit
description: Audit a harness against the pinned orchestration doctrine and bring it up by the right amount, one switchable module at a time (padlock, ruler seal, fixture gate, sign gate, trial record, stops, seat cards, proposals, autonomy registry, selection fixture, evaluator independence, conductor).
---

# Seal kit

Brings an existing harness up to the pinned doctrine (`kb/MANIFEST.json`), one module at a time, without breaking what works.

**Status:** v0. This file is the procedure. The scripts that enforce it are specified in `CONTRACT.md`
and not built yet. Until they exist, run each seat as its own fresh session.

## Seats (never merge two of them)
- **Auditor:** read-only on the target. Finds gaps per module, later runs each module's probe. Never proposes.
- **Recommender:** reads the audit, `modules/catalog.json`, the switches and the sizing. Writes proposals. Never verifies.
- **Owner:** sets the switches, approves proposals in a file, signs keep or kill, writes and seals guarded files.
- **Launcher:** a plain script or the owner. Starts one worker per approved proposal.
- **Worker:** one approved proposal, the files it names, then stops.

## Steps
1. **Pin check.** Hash every file in the local doctrine folder and match each to `kb/MANIFEST.json` by sha256. Any mismatch: stop, `FAILED:DOCTRINE_MISMATCH`.
2. **Size the harness.** Task class, scale, blast radius, reversibility, current level, models used. Set a ceiling 0–3.
   If the last audit predates a model change or is over 90 days old, say it is stale.
3. **Read the switches** (`config/switches.example.json` shape). Skip modules that are `off`.
4. **Audit** (auditor). For each module on `audit` or higher: check its audit signals (`modules/Mxx-*.md`).
   Write a module board (absent | partial | ok | n/a, evidence paths) and findings that cite a rule in `kb/`.
   Mixed or unknown generation: block that area, ask one question.
5. **Recommend** (recommender, fresh context). For modules on `propose` or higher: one proposal per finding
   (`templates/PROPOSAL.md`), at or below the switch level and the ceiling. Order: needs first, then severity,
   then cost. Anything bigger goes on the OVERKILL list with the size gap named. Deletions are allowed.
6. **Approve.** The owner approves in a file. No file, no worker.
7. **Apply.** One worker per approved proposal (`templates/TASK.md`). Execution files only.
8. **Verify** (auditor, fresh). Run the module's probe. Commit only if the finding cleared, the probe proved the
   effect, nothing new broke and the target's own tests pass. Otherwise revert.

## Always
- Never modify the target while auditing. Dry run is the default.
- Proposals that change behaviour carry a baseline, a predicted number and a selection run.
- Outputs carry file paths, domain terms and numbers only. Never images or text copied from the target's notes.
- Plain words. Summary ≤ 5 lines, item ≤ 15 words, question ≤ 20 words.

## Files
`CONTRACT.md` (build spec) · `modules/` (catalog + one page per module) · `config/` (switch file) ·
`templates/` (proposal, task, check contract, agent cards, bus, procedure, plan) · `kb/` (hashes of the pinned doctrine) ·
`docs/` (changelog, where each module came from)
