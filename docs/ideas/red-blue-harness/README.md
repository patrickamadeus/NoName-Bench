# Red Blue Harness

This folder captures the proposal to adapt an AlphaLab-style autonomous research
harness to the `backdoor-trigger-recovery` MLAgentBench task.

The short version:

```text
Keep MLAgentBench as the fixed evaluator.
Build a red/blue multi-agent research harness above it.
Compare that harness objectively against simpler research-loop baselines.
```

## Folder Contents

- [overview.md](overview.md): conceptual strategy and architecture.
- [experiment_design.md](experiment_design.md): objective baselines, controls,
  metrics, and falsifiable hypotheses.
- [ablation.md](ablation.md): component-level ablation matrix and
  interpretation rules.
- [objective.md](objective.md): the concrete research objective, success
  criteria, and non-goals.
- [hypothetical_presentation.md](hypothetical_presentation.md): concise
  showcase deck outline if the proposed results hold.
- [compact_presentation.md](compact_presentation.md): 7-slide compact version
  centered on the agentic architecture schema.
- [chat_session/](chat_session/): compiled record of the brainstorming session
  that produced this proposal.

## Core Claim To Test

The proposal is not that more agents are automatically better. The claim must be
tested under matched budgets:

> A structured red/blue research harness can discover better MLAgentBench task
> methods than single-shot LLM coding, single-agent ratchet loops, or scripted
> hyperparameter search, when all approaches receive the same evaluation,
> compute, token, and wall-clock budgets.

## Relationship To Existing Docs

Read these first if the task itself is not clear:

- [../../backdoor-trigger-recovery.md](../../backdoor-trigger-recovery.md)
- [../../metrics-and-baseline.md](../../metrics-and-baseline.md)
- [../../agent-vs-model-training.md](../../agent-vs-model-training.md)
