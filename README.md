# seal-kit

A skill that audits an agent harness against a pinned doctrine and upgrades it by the right amount.
Twelve modules, each with its own switch. An auditor finds gaps. A separate recommender proposes fixes.
The owner approves. A worker applies one fix. The auditor proves the effect. Then commit, or revert.

## Status
v0: procedure + build spec + templates. The scripts are specified in `CONTRACT.md` for a builder
(Fable 5.2) to plan first, then build on a branch.

## The twelve modules
| | Module | In one line |
|---|---|---|
| M1 | padlock | Guarded files stay out of every session's write scope |
| M2 | ruler-seal | Verifiers are hashed; a mismatch stops the run |
| M3 | fixture-gate | A check proves itself on a planted pass and fail first |
| M4 | sign-gate | Selection reports; only the owner's sign keeps a change |
| M5 | trial-record | One append-only line per trial, written by the harness |
| M6 | liveness-stops | Clean stops; dead loops get noticed |
| M7 | seat-etiquette | Short agent cards, a reply shape, a one-writer bus |
| M8 | proposal-ledger | Baseline first; proposals with numbers; re-testable rows |
| M9 | autonomy-registry | Lit or dark per loop, set by the check's strength |
| M10 | selection-fixture | Evidence, regression and a holdout the loop never sees |
| M11 | evaluator-independence | Another model family grades; honesty is probed |
| M12 | conductor | A script runs any control flow you can draw |

Start with everything on `audit`, then install one module at a time. Walls first: M1 before M7.

## Layout
- `SKILL.md`: the skill and its steps
- `CONTRACT.md`: what the builder must build, and the tests that prove it
- `modules/`: `catalog.json` and one page per module
- `config/switches.example.json`: the owner's switch file
- `templates/`: proposal, task, check contract, orchestrator and executor cards, bus, procedure, plan
- `kb/MANIFEST.json`: hashes of the pinned doctrine (the doctrine itself is kept outside this repo)
- `docs/`: changelog and where each module came from

## Rules that never bend
- The auditor never proposes. The recommender never verifies. Only the owner signs.
- Nobody but the owner writes verifiers, fixtures, seals, the selection script or this repo's `main`.
- Outputs never carry a target's images or notes: paths, terms and numbers only.
