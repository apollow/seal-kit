# How a change gets made (evolve + keep or kill)

Plain rules for any change to a harness's output or to the harness itself. One change at a time.

1. Ruler first. A script scores the work in numbers. It is a seal piece: the owner writes it.
2. Baseline. Score the current work before any change, and write the number down.
3. Proposal (templates/PROPOSAL.md). Written before the run:
   - edit: the one change, exact file and value
   - evidence: where the problem shows (a file, a number, a run)
   - prediction: the number you expect after, and what must not get worse
   - revert: how to put it back
4. Approval. The owner says yes, in a file.
5. Apply. Execution files only. Never the checks, fixtures, seals or selection script.
6. Fresh rerun on the same fixture. Selection compares old and new and reports.
7. Keep or kill. The owner signs. A miss is reverted and is still evidence.
8. One line per trial in the record, written by the harness, kept for good.

Changing a ruler is a harness change: its own proposal, a two-sided fixture from the owner's hand, the owner's
seal, then a full re-score in its own step. Never in the same step as a change it judges.
