CONTRACT — harness-upgrade skill (seal kit), v2
Builder: Fable 5.2 | Owner: the repo owner | Language: Python 3 (stdlib first)

WHAT CHANGED FROM v1 (2026-11-25)
- The auditor no longer proposes. A separate RECOMMENDER proposes; the auditor finds and verifies.
  Whoever writes a proposal cannot grade it.
- The upgrade is a catalog of twelve MODULES. Each one has its own switch.
- Behaviour-changing proposals carry a predicted number and a selection run.
- Dry runs on real targets happen on the owner's machine, never in your build environment.
- The doctrine is pinned by hash (kb/MANIFEST.json) and kept outside this repo.
- Outputs never carry a target's pictures or notes: file paths, domain terms and numbers only.
- The kit re-audits after a model change or 90 days, and may propose deleting what no longer earns its place.

WHY
The owner has harnesses from several generations, and wants one skill that brings any of them up to the
doctrine in his KB, by the right amount, one switchable piece at a time, without breaking what works.
You design the skill. This contract fixes the walls and the proofs. Everything inside the walls is yours.
Examples are illustrations, not specs. Field and file names are suggestions; the decisions they serve are fixed.

────────────────────────────────
FIXED — invariants (do not change; if you think one is wrong, argue it in the plan)
1. Separation of duties
   - Auditor: read-only on the target. Finds gaps per module and later verifies fixes.
     Never proposes, never edits the target, never writes seal pieces, never launches the worker.
   - Recommender: reads the audit, the module catalog, the switches and the sizing. Writes proposals
     and the OVERKILL list. Never verifies, never edits the target. A cheap model is fine here.
   - The owner: sets the switches, approves each proposal. Approval is a recorded file, not a chat message.
   - Launcher: a plain script (not a model) starts the worker per approved proposal.
   - Worker: stateless. One approved proposal per run. Writes only the files that proposal names. Then stops.
2. Neither the worker nor the recommender can write the auditor (its rules, code, findings log),
   the KB pin, the switch file or the approvals.
3. Seal pieces (verifiers, fixtures, holdouts, seal hashes, selection scripts): the worker may build
   plumbing. The owner picks fixture and holdout contents and approves every seal file.
4. Verify, then commit. After each worker run the auditor re-runs fresh.
   Commit only if: finding cleared AND effect proven AND no new findings AND the target's own tests pass.
   Otherwise revert that change. "Pattern gone" is not proof: each module ships an effect probe (MODULES).
5. The auditor is long-running as a role, not a session. Each run rebuilds from files:
   target, rules, findings log, KB pin. No carried context.
6. Doctrine is a pinned input: a local folder at <KB_PIN_PATH> that must match kb/MANIFEST.json
   (id, sha256, bytes; files are matched by hash, no names stored). Check it before every run. Every finding cites a rule ID that exists in that pin.
7. Proportionality. Size the harness before proposing anything. Set a ceiling (0–3).
   Smallest fix that closes each finding. No new agents, roles or services unless a finding cannot
   close without them. Proposals above the ceiling go to a separate OVERKILL list, never hidden.
   The owner sets the level per proposal; overrides are logged.
8. Ambiguity. Unknown or mixed generation → do not guess. Block that area, write a diagnosis,
   ask the owner one question.
9. Readability. Plain words, short sentences. Caps enforced by a checker script:
   summary ≤ 5 lines · item ≤ 15 words · question ≤ 20 words · no jargon without a one-line gloss.
10. Auditing never modifies the target. Dry run is the default.
11. Behaviour-changing proposals carry predicted_metric, predicted_delta and a selection run:
    old vs new on the same sealed fixture. No number, no proposal.
12. Content boundary. Outputs never embed target images or quote the target's art notes.
    File paths, domain terms and numbers only.
13. Re-audit. Each audit records the model generations the target uses. A model change, or 90 days,
    marks the audit stale and asks for a fresh one (harnesses are 90-day artifacts).
14. Deletion is a fix too. The recommender may propose removing a component. Its probe is ablation:
    take it out; if the target's checks still pass, it was scar tissue.

────────────────────────────────
MODULES — one switch each. Full detail in modules/Mxx-*.md and modules/catalog.json.
Switch file (the owner writes it): per module, state off | audit | propose | install, and a level 0–3.
off: no findings. audit: findings only. propose: findings and proposals. install: approved proposals may run.

 M1 padlock           guarded files stay out of every session's write scope        needs: —
 M2 ruler-seal        verifiers are hashed; a mismatch stops the run               needs: M1
 M3 fixture-gate      every check passes a planted pass and fails a planted fail   needs: —
 M4 sign-gate         selection reports; only the owner's sign keeps a change           needs: M5
 M5 trial-record      one append-only line per trial, written by the harness       needs: —
 M6 liveness-stops    stops, death clauses, stale alarms, trigger hygiene          needs: —
 M7 seat-etiquette    agent cards, reply shape, one-writer bus, read-back          needs: M1
 M8 proposal-ledger   proposals with numbers; baseline first; intervention ledger  needs: —
 M9 autonomy-registry lit or dark per loop, set by the check's back pressure        needs: M2
M10 selection-fixture evidence / regression / holdout; fresh runs; gap per round   needs: M1
M11 evaluator-indep.  other model family, no shared context, impossible-task probe needs: —
M12 conductor         a script runs drawable control flow; no free-text model peers needs: —

The recommender orders proposals by: needs first, then severity, then cost. Walls before rules.
Each module ships: audit signals · level 1 (smallest install) · levels 2–3 · an effect probe ·
a broken fixture the probe must catch and a fixed fixture it must pass.

────────────────────────────────
OPEN — you design these, and justify each choice in the plan
- How doctrine becomes checkable rules, and how each module's audit signals are detected
- Finding categories; how generations are detected and profiled
- Sizing heuristics and what each ceiling level means
- File layout, CLI shape (switches per module), how approval is recorded
- How each probe proves effect, not just absence
- Which modules ship first (small and real beats broad and shallow)
Propose anything better than what this contract implies. Say what and why.

────────────────────────────────
PLAN FIRST — stop before code
Write PLAN.md (≤ 1 page, same readability caps; template in templates/PLAN.md): your design in plain
words; for each FIXED item the mechanism that enforces it (not a promise); a decision → field map for
every output the owner reads; the tests that will prove DONE; where you disagree with this contract and why;
open questions. Print PLAN_READY and stop. Build only after the owner approves.

────────────────────────────────
INPUTS
- This contract, modules/, templates/, config/switches.example.json
- KB pin: <KB_PIN_PATH> on the owner's machine, checked against kb/MANIFEST.json (read-only).
  The doctrine never enters this repo. Build against small stand-in docs.
- Real targets: <TARGET_PATHS>, read-only, given by the owner at run time and audited only on their machine.
  Nothing from them enters this repo, its tests or its fixtures.
- Repo: this one. Work on a branch; never push to main.
Missing input → FAILED:MISSING_PARAM

OUTPUTS (runtime)
The owner must be able to decide from these alone. Each field names its decision.
Proposal (per finding; template in templates/PROPOSAL.md):
  id · module, level                    — DECISION: which switch, how far
  rule_id, doctrine_version             — DECISION: grounded in doctrine or invented?
  evidence_paths[]                      — STRUCTURE
  severity: block|warn|info             — DECISION: approval order
  what (≤10 words) · fix (≤2 lines)     — STRUCTURE
  why_it_matters (≤15 words)            — DECISION: worth doing?
  cost: small|medium|large              — DECISION: worth the effort?
  baseline, predicted_metric, predicted_delta, selection_run — DECISION: falsifiable?
  touches_seal: bool                    — DECISION: the owner writes/approves seal content
  removes: bool                         — DECISION: a deletion (ablation) proposal?
  break_risk (≤15 words)                — DECISION: safe to approve?
  verify_by (the module probe)          — DECISION: can the fix be proven?
Module board (once per audit): per module: status absent|partial|ok|n/a, evidence, recommended level
                                        — DECISION: which switches to turn on
Sizing (once per audit): task_class, scale, blast_radius, reversibility, current_level,
  recommended_ceiling 0–3, reasons[] (≤3, ≤15 words each), models_seen[], audited_at
                                        — DECISION: how much conversion fits; is the audit stale?
OVERKILL entry: id, what (≤10 words), why_overkill (≤15 words, names the size gap),
  would_fit_when (≤15 words)            — DECISION: skip now, revisit later?
Ambiguity diagnosis: generation_guess[], found[], missing[], conflicts[], blocked_checks[],
  question (≤20 words)                  — DECISION: the owner's one answer unblocks the area
Verification result (per proposal): cleared, effect_proven + how, regressions[], target_tests_pass,
  commit_ok                             — DECISION: commit or revert
Plus a top summary the owner can read in 30 seconds.

BUILD OUTPUTS
- The skill (SKILL.md + scripts), tests, small fixture harnesses (a broken and a fixed one per module),
  plain-words README.
- On a branch, never main. Push only after all tests pass. The owner merges.

DONE (each line backed by a test that runs)
- Read-only: audit a fixture harness; every file hash identical before/after
- Worker writes outside its named files → BOUNDARY_VIOLATION, nothing committed
- Worker or recommender attempts to write an auditor file, the pin, the switches or approvals → blocked
- No approval file → launcher refuses to start the worker
- Fake fix caught: an editable "hash lock" clears the pattern but effect_proven = false, no commit
- Proportionality, two-sided: small script harness → ceiling ≤ 1 and no OVERKILL item in the main list;
  multi-agent loop harness → higher ceiling. Every OVERKILL item's why_overkill names a size gap
- Mixed-generation fixture → full diagnosis, zero proposals for that area
- Readability checker passes on all outputs AND fails on a planted over-cap output
- Every rule_id exists in the pinned KB; KB manifest mismatch → FAILED:DOCTRINE_MISMATCH first
- Same unchanged harness audited twice → same findings
- A module switched off produces nothing; switched to audit, findings but no proposals
- Each module's probe passes on its fixed fixture and fails on its broken fixture (12 × 2 tests)
- A planted behaviour-change proposal without a number → FAILED:NO_NUMBER
- No output contains an image or text copied from a target's notes (checked by a scan)
- Plants caught: agent-written notes used as the record (M5); a verifier any session can re-seal (M2);
  a script that keeps a change on its own (M4); selection on cached results (M10); a judge-only loop
  marked dark (M9); a semantic gate of the same model family (M11); two model seats in free text (M12)
- A recorded model change → the audit is marked stale (invariant 13)
- An ablation proposal on a dead component passes its probe; on a live one it fails
- Dry run on the real targets is done by the owner on their machine: report produced, targets byte-identical
Print: DONE:<tests passed>/<total>:<branch>:<commit_sha>

FAILURE SIGNALS (all escalate; never auto-retry a commit, push, or worker write)
FAILED:AMBIGUOUS_SPEC · FAILED:MISSING_PARAM · FAILED:AMBIGUOUS_HARNESS:<area> ·
FAILED:DOCTRINE_MISMATCH:<rule|version> · FAILED:NOT_APPROVED:<id> · FAILED:BOUNDARY_VIOLATION:<file> ·
FAILED:VERIFY:<id>:<reason> · FAILED:REGRESSION:<test> · FAILED:READABILITY:<output>:<cap> ·
FAILED:NO_NUMBER:<id> · FAILED:CONTENT_BOUNDARY:<output> · FAILED:STALE_AUDIT · FAILED:PUSH ·
FAILED:MAX_ATTEMPTS (3 build/test cycles, then stop and report)

BOUNDARY (for you, during the build)
WRITES: this repo, on a branch. READS (never modify): kb/MANIFEST.json, any sample harness.
You never open the real targets. Runtime: one audit per target at a time (lock file);
the findings log is append-only and the auditor is its only writer.

DEPENDENCIES
- a stand-in pin for tests; the owner's real pin matches kb/MANIFEST.json · push access to this repo's branch · nobody edits the sample
  harnesses during the build

Before you start: the owner writes down the failures they expect from this build. Compare PLAN.md to that list.
