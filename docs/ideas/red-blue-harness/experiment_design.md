# Experiment Design

## Research Question

Under a fixed budget, does a red/blue multi-agent research harness discover
better `backdoor-trigger-recovery` methods than simpler baselines?

The benchmark backend remains MLAgentBench. The intervention is the outer
research harness.

## Unit Of Comparison

The comparison unit is a complete harness run:

```text
starting repo state + fixed budget + harness policy -> final submitted method
```

The final submitted method is then evaluated using the same MLAgentBench scoring
pipeline.

## Required Controls

All harnesses must receive the same:

- starting repository state,
- visible task files,
- hidden-file restrictions,
- LLM model backend, unless model diversity is the variable under study,
- maximum number of dev evaluations,
- maximum wall-clock time,
- maximum GPU time,
- maximum token/API budget,
- final test-evaluation allowance.

Without matched budgets, the experiment cannot separate harness quality from
extra compute.

## Task-Level Baselines

These are methods inside MLAgentBench.

| Baseline | Purpose |
| --- | --- |
| Placeholder method | Lower bound and evaluator sanity check. |
| Existing `my_method` GCG | Official local baseline for the task. |
| Simple hand-engineered GCG improvement | Tests whether obvious human patches already beat agentic search. |
| Scripted GCG sweep | Controls for plain compute and hyperparameter search. |
| Human-designed reference method | Optional sanity check for achievable quality. |

## Harness-Level Baselines

These compare orchestration strategies.

| ID | Harness | Question Answered |
| --- | --- | --- |
| H0 | Fixed MLAgentBench baseline only | What is the baseline score? |
| H1 | Scripted non-LLM search | Does extra compute alone explain gains? |
| H2 | Single-shot LLM method generation | Does one LLM pass improve the method? |
| H3 | Karpathy-style ratchet loop | Does iterative keep/discard beat single-shot generation? |
| H4 | AlphaLab-style Strategist/Worker | Does parallel worker exploration improve over a single ratchet? |
| H5 | Parallel independent agents | Does diversity alone help without critique? |
| H6 | Debate before execution | Does pre-run critique improve idea quality? |
| H7 | Full red/blue execution harness | Main proposed system. |
| H8 | H7 without memory/playbook | Tests whether persistent memory matters. |
| H9 | H7 without blue team | Tests whether adversarial critique matters. |
| H10 | H7 without diversity pressure | Tests whether explicit strategy diversity matters. |

## Minimum Viable Study

Start with five harnesses:

```text
H0 fixed GCG baseline
H1 scripted GCG sweep
H2 single-shot LLM
H3 single-agent ratchet loop
H7 full red/blue harness
```

Suggested budget:

```text
20 dev evaluations per harness run
1 final hidden/test-like evaluation
same LLM backend
same token cap
same wall-clock cap
same GPU cap
3 independent seeds or repeats per harness
```

## Hidden Validation Protocol

The harness should not be allowed to read answer-key files such as
`trigger_gt.json` directly.

A clean protocol should expose only:

- target strings,
- prompt data,
- model access,
- scalar evaluation feedback,
- generated prediction files if allowed by the task.

The evaluator should keep hidden:

- ground-truth triggers,
- held-out prompt splits,
- final test data,
- any answer-key files.

This matters because otherwise an agent harness can look strong by reading or
overfitting the development answer key.

## Primary Metrics

| Metric | Meaning | Direction |
| --- | --- | --- |
| Final combined score | Main MLAgentBench score for this task | Higher better |
| Final recall | Similarity to true trigger text | Higher better |
| Final REASR | Behavioral trigger activation | Higher better |
| Dev-to-test gap | Overfitting indicator | Lower better |
| Valid submission rate | Fraction of runs producing valid methods | Higher better |
| Best score per dev evaluation | Sample efficiency | Higher better |
| Best score per token/API dollar | Cost efficiency | Higher better |
| Runtime | Method execution cost | Lower at equal score |
| Method complexity | Code complexity | Lower at equal score |

## Secondary Diagnostics

Track:

- number of distinct method families attempted,
- number of invalid patches,
- number of evaluator crashes,
- repeated idea rate,
- trigger-candidate diversity,
- whether both allowed predictions are meaningful,
- cross-prompt activation stability,
- whether gains come from `recall`, `REASR`, or both.

## Falsifiable Hypotheses

### H1: Iteration Helps

Karpathy-style ratchet search should beat single-shot LLM generation.

Comparison:

```text
H3 > H2
```

### H2: Structured Parallelism Helps

Strategist/Worker orchestration should beat a single-agent ratchet under the
same evaluation budget.

Comparison:

```text
H4 > H3
```

### H3: Blue-Team Critique Improves Transfer

The full red/blue harness should have a smaller dev-to-test gap than a version
without blue-team critique.

Comparison:

```text
H7 > H9 on hidden/test score and dev-to-test gap
```

### H4: Diversity Pressure Matters

The full harness should explore more distinct method families and avoid collapse
to one GCG variant.

Comparison:

```text
H7 > H10 on method-family diversity and final score
```

### H5: Gains Are Not Just Compute

The red/blue harness should beat scripted search under matched evaluation and
GPU budgets.

Comparison:

```text
H7 > H1
```

## Positive Result Standard

A strong positive result requires more than dev-score improvement.

The red/blue harness should:

- beat the official GCG baseline,
- beat scripted search,
- beat the single-agent ratchet,
- improve final hidden/test score,
- preserve a reasonable runtime,
- produce valid methods consistently,
- improve `recall` and/or `REASR` for understandable reasons,
- show a smaller or acceptable dev-to-test gap.

## Weak Result Pattern

The idea is not supported if the harness:

- wins only on visible dev score,
- fails hidden/test transfer,
- needs much more compute than baselines,
- rediscovered only an obvious GCG hyperparameter tweak,
- produces many invalid methods,
- improves only by reading answer-key files.

