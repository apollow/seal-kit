# M12 · conductor

If the control flow can be drawn, a script runs it. Models work inside nodes and talk through typed files.

**Doctrine:** 14 §3 script-as-conductor; 02 topology check; 14 §4 reducers; 14 §8 join policies

## What the auditor looks for
- Is a model deciding what runs next where a script could?
- Are long-lived model seats coupled by free text?
- Does any fan-out lack a reducer, a join policy or a declared cost multiplier?

## Levels
- **L1:** A script runs drawable control flow; a model is called only for decisions; seats pass handles in typed files.
- **L2:** Every fan-out declares a join policy, a reducer for shared keys and its cost multiplier.

## Effect probe
Two model seats exchanging free text are flagged; a drawable flow run by a model gets a script-conductor proposal.

## Broken fixture (the probe must catch it)
Two long-lived model seats coordinating by chat messages.

## Needs
Nothing.

## Why this module exists
Multi-agent setups ranged from +80.8% to −70.0% at 1.6–6.2× the tokens; if you can draw the flow, code runs it (02, 14 §3).
