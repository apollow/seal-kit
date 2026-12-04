# The bus: how the orchestrator and an executor talk

Two folders, one writer each. Messages are files, never chat relays.
- `<bus>/to-exec/NNN-<name>.md`    written by the orchestrator. Read by the executor.
- `<bus>/from-exec/NNN-<name>.md`  written by the executor. Read by the orchestrator.
Same NNN for a task and its reply.

Trigger: the orchestrator dispatches (a subagent with a fresh context), or the owner says "read the bus"
to a fresh executor session. Nothing polls.

Authority: a task carries the owner's say-so for Execution files only. It never covers the guarded files.
Keep or kill is signed by the owner, never by a session.

Reply shape: STATUS DONE | FAILED:<CATEGORY>:<detail> | NEEDS_DECISION
  CHANGED (files) · VERIFIED (commands run + output) · NOT VERIFIED · ATTENTION (one decision) · NOTICED
