# Decision Log

## Decision Summary

The session made six concrete decisions and deferred several implementation
choices.

## Decisions

### Decision 1: Keep MLAgentBench As Evaluator

- Decision: The red/blue harness will not replace MLAgentBench.
- Reason: MLAgentBench defines the task, method interface, dev/test phases, and metrics.
- Alternatives considered: Build a new benchmark or use agents as the benchmark itself.
- Confidence: High.
- Owner or next action: Future implementation should call the existing MLAgentBench commands.

### Decision 2: Treat The Harness As Outer Optimizer

- Decision: The multi-agent system sits above `env/methods/` and edits or creates candidate methods.
- Reason: This preserves a stable scoring backend while allowing research-loop experimentation.
- Alternatives considered: Train a new model or modify the evaluator.
- Confidence: High.
- Owner or next action: Create harness-neutral runner before any full red/blue implementation.

### Decision 3: Separate Task Baselines From Harness Baselines

- Decision: The JSON baseline values are insufficient for evaluating AlphaLab-style orchestration.
- Reason: They measure task methods, not research processes.
- Alternatives considered: Compare only against the existing GCG score.
- Confidence: High.
- Owner or next action: Implement harness-level baselines H0-H7.

### Decision 4: Use Matched Budgets

- Decision: All harnesses must receive equal evaluation, GPU, wall-clock, and token budgets.
- Reason: Otherwise a multi-agent system may win only by spending more resources.
- Alternatives considered: Open-ended overnight runs without normalization.
- Confidence: High.
- Owner or next action: Define budget config before experiments.

### Decision 5: Include Hidden Validation / No-Peeking Rules

- Decision: Agents should not directly read ground-truth trigger files.
- Reason: The task is invalid if the harness reads answer keys.
- Alternatives considered: Let agents see all dev files and rely on final test only.
- Confidence: High.
- Owner or next action: Build restricted views or evaluator-only answer-key access.

### Decision 6: Create A Strategy Folder Under `docs/ideas/`

- Decision: Store the proposal under `docs/ideas/red-blue-harness/`.
- Reason: The user requested a folder with a max three-term dashed name summarizing the strategy.
- Alternatives considered: Longer name such as `red-blue-agentic-research-harness`.
- Confidence: High.
- Owner or next action: Maintain the folder as the proposal matures.

## Deferred Decisions

| Decision | Why Deferred | Next Clarification |
| --- | --- | --- |
| Outer LLM model backend | Depends on API/local model availability and budget. | Choose one backend for the first controlled study. |
| Exact hidden split | Requires implementation details around files and evaluator access. | Decide whether to create a local hidden validation copy. |
| Number of independent runs | Depends on runtime and GPU budget. | Start with 3 repeats if feasible. |
| Whether to include multiple MLAgentBench tasks | First task should be validated before broadening. | Start with `backdoor-trigger-recovery`. |
| Full AlphaLab features | Playbook and multi-model campaigns may be overkill initially. | Add after runner and baselines exist. |

## Rejected Alternatives

### Replacing MLAgentBench

Rejected because it would remove the stable evaluation backend and make results
harder to compare.

### Reporting Only Best Dev Score

Rejected because it encourages overfitting and does not establish real harness
quality.

### Building Full Red/Blue System First

Rejected as premature. The neutral runner and baselines should come first.

