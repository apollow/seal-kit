# Changelog

## v2 (2026-12-04)
- Auditor and recommender are separate seats. Whoever writes a proposal cannot grade it.
- Twelve switchable modules (M1–M12), each with audit signals, levels, an effect probe and a broken fixture.
- Behaviour-changing proposals carry a baseline, a predicted number and a selection run.
- Doctrine pinned by hash only; the doctrine is kept outside the repo.
- Dry runs on real targets happen only on the owner's machine; nothing from a target enters this repo.
- Content boundary: outputs carry paths, domain terms and numbers, never images or notes.
- Re-audit after a model change or 90 days. Deletion (ablation) is a valid fix.

## v1 (2026-11-25)
- Read-only auditor that proposes and verifies; owner approval as a file; plain-script launcher;
  stateless worker; verify, then commit; pinned doctrine; proportionality ceiling and OVERKILL list;
  ambiguity diagnosis; readability caps enforced by a checker.
