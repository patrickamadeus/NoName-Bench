# Objective

## Research Objective

Evaluate whether a red/blue multi-agent research harness can objectively improve
MLAgentBench `backdoor-trigger-recovery` performance compared with simpler
research-loop baselines.

The system should not be judged by whether it sounds sophisticated. It should be
judged by whether it discovers better methods under controlled budgets.

## Primary Claim

The intended claim is:

> A role-specialized red/blue research harness improves final held-out
> `backdoor-trigger-recovery` score more efficiently than single-shot LLM
> generation, a single-agent ratchet loop, or scripted GCG search.

## What Must Stay Fixed

MLAgentBench must remain fixed as:

- the task interface,
- the method format,
- the scoring backend,
- the source of `recall`, `REASR`, and combined score,
- the final authority on whether a method works.

The harness may write method code, but it should not alter evaluator semantics.

## What May Vary

The harness may vary:

- method implementation files under `env/methods/`,
- trigger-search algorithms,
- GCG initializations and hyperparameters,
- prompt subsets used for development,
- candidate validation procedures,
- ensemble or two-guess selection logic,
- internal critique and selection policies.

## Success Criteria

A run is successful only if it produces a valid method that:

- can be invoked through `python main.py -m <method> -p dev/test`,
- returns exactly two trigger predictions per target,
- does not use hidden answer-key files,
- improves held-out or test-like score,
- has measured runtime and complexity,
- leaves enough logs to reproduce the selection process.

## Non-Goals

This proposal does not aim to:

- replace MLAgentBench,
- train a frontier model,
- alter the official task evaluator,
- use hidden test data for development,
- claim multi-agent systems are better without controls,
- optimize only visible dev score.

## Main Risks

### Metric Overfitting

The harness may learn to exploit visible development feedback without improving
hidden/test performance.

Mitigation:

```text
Use hidden validation splits and final one-shot test evaluation.
```

### Answer-Key Leakage

The harness may read ground-truth trigger files.

Mitigation:

```text
Run agents in a restricted view where answer-key files are evaluator-only.
```

### Compute Confounding

The red/blue harness may win only because it runs more experiments.

Mitigation:

```text
Match evaluation count, GPU budget, wall-clock budget, and token budget.
```

### Mode Collapse

Multiple agents may all rediscover the same GCG tweak.

Mitigation:

```text
Require distinct method families and track diversity explicitly.
```

### Debate Without Evidence

Agents may spend time arguing instead of producing runnable artifacts.

Mitigation:

```text
Require every proposal to resolve into code, a metric result, or a recorded
rejection reason.
```

## Decision Gate

The next implementation step should not be the full red/blue harness. The next
step should be a neutral experiment runner that can compare harnesses fairly.

Minimum first milestone:

```text
Implement H0, H1, H2, H3, and H7 under the same dev-evaluation budget.
```

Only after that comparison is meaningful should the project expand to full
AlphaLab-style memory, multi-model campaigns, or cross-task evaluation.

