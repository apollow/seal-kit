# <NNN> · <task, ≤10 words>

From: the orchestrator. Approved: <proposal id, date, by the owner>.

## Why
One or two lines. Link the proposal.

## W · Will-be
The files this task produces or changes, exactly. A reply in the bus with the same number.

## I · Inputs
The exact files to read. Nothing else.

## N · Needs
What must be true before starting (a snapshot taken, a tool present).

## B · Boundaries
- Change only the files under Will-be.
- Never touch the guarded files (see the agent card).
- No extra cleanup, refactors or comments.

## D · Done-when
- Structural: the checks a script runs, and their expected output.
- Semantic: what the owner or the clean reviewer judges. Not the executor.

## D · Detect-fail
- FAILED:BOUNDARY_VIOLATION:<file> → stop, nothing kept
- FAILED:AMBIGUOUS_SPEC:<section> → stop, ask
- FAILED:NO_PROGRESS → same blocker twice, stop
- NEEDS_DECISION → one question for the owner in ATTENTION

## Reply shape
STATUS (DONE | FAILED:<CATEGORY>:<detail> | NEEDS_DECISION) · CHANGED · VERIFIED (commands + output) ·
NOT VERIFIED · ATTENTION · NOTICED. Then list what you assumed but was not stated.
