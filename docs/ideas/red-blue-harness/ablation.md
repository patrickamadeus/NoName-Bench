# Ablation Plan

## Purpose

The ablation plan tests whether the proposed red/blue harness improves
MLAgentBench results because of its agentic components, rather than because it
uses more compute, more attempts, or more hidden feedback.

The main question is:

```text
Which parts of the red/blue harness actually matter?
```

The proposed full system is:

```text
H7: Full red/blue execution harness
```

It includes:

- strategist,
- red method-generation agents,
- blue critique/stress-test agents,
- judge,
- iterative execution loop,
- persistent playbook/memory,
- diversity pressure,
- measured selection.

Each ablation removes or simplifies one of those components.

## Component Matrix

| Harness | LLM? | Iterative? | Parallel? | Strategist? | Blue Critic? | Memory? | Diversity Pressure? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H0 Fixed GCG | No | No | No | No | No | No | No |
| H1 Scripted search | No | Yes | Optional | No | No | No | Optional |
| H2 Single-shot LLM | Yes | No | No | No | No | No | No |
| H3 Ratchet | Yes | Yes | No | No | No | Minimal logs | No |
| H4 Strategist/Worker | Yes | Yes | Yes | Yes | No | Yes | Maybe |
| H5 Parallel independent | Yes | Maybe | Yes | No | No | No | No |
| H6 Debate pre-run | Yes | Maybe | Yes | Maybe | Yes | Maybe | Maybe |
| H7 Full red/blue | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| H8 No memory | Yes | Yes | Yes | Yes | Yes | No | Yes |
| H9 No blue team | Yes | Yes | Yes | Yes | No | Yes | Yes |
| H10 No diversity | Yes | Yes | Yes | Yes | Yes | Yes | No |

## Core Ablations

### H8: No Memory / No Playbook

```text
H8 = H7 without persistent memory/playbook
```

Purpose:

Tests whether the playbook actually improves later experiment choices.

Interpretation:

- If `H7 > H8`, persistent memory is useful.
- If `H7 ~= H8`, memory may be unnecessary overhead.
- If `H8 > H7`, memory may be accumulating misleading lessons or causing
  premature convergence.

Mechanism tested:

```text
Does accumulated experiment knowledge improve future search decisions?
```

Required logs:

- playbook entries used by H7,
- method ideas repeated by H8,
- score progression per evaluation,
- number of rediscovered failed ideas.

### H9: No Blue Team

```text
H9 = H7 without blue-team critique
```

Purpose:

Tests whether adversarial critique improves robustness and hidden/test transfer.

Interpretation:

- If `H7 > H9` on hidden/test score and dev-to-test gap, blue-team critique is
  valuable.
- If `H7 ~= H9`, critique is not adding measurable value.
- If `H9 > H7`, blue-team critique may be blocking useful high-risk experiments.

Mechanism tested:

```text
Does critique catch brittle, invalid, or overfit methods before promotion?
```

Required logs:

- blue-team objections,
- methods rejected because of critique,
- later scores of accepted versus rejected method families when tested,
- invalid submission rate.

### H10: No Diversity Pressure

```text
H10 = H7 without explicit method-family diversity requirements
```

Purpose:

Tests whether multiple agents collapse to the same local optimum without
explicit diversity pressure.

Interpretation:

- If `H7 > H10`, explicit diversity helps.
- If `H7 ~= H10`, spontaneous diversity may be sufficient.
- If `H10 > H7`, diversity pressure may be forcing weak method families.

Mechanism tested:

```text
Does role/method diversity prevent repeated GCG-only local search?
```

Required logs:

- method-family labels,
- duplicate idea rate,
- trigger-candidate diversity,
- best score by method family.

## Supporting Comparisons

### H5: Parallel Agents Without Critique

```text
H5 = multiple independent agents, no structured debate or blue team
```

Purpose:

Separates parallel sampling from red/blue critique.

Interpretation:

- If `H5 > H3`, parallel exploration helps.
- If `H7 > H5`, structured critique and coordination add value beyond parallel
  sampling.
- If `H5 ~= H7`, the red/blue machinery may be unnecessary.

### H6: Debate Before Execution

```text
H6 = agents debate and critique candidate ideas before expensive evaluation
```

Purpose:

Tests whether pre-run critique improves experiment selection efficiency.

Interpretation:

- If H6 improves score per evaluation, debate is useful as a filter.
- If H6 reduces final best score, debate may be over-filtering speculative
  ideas.

### H4: Strategist/Worker Without Full Red/Blue

```text
H4 = strategist assigns work to parallel workers, but no adversarial blue team
```

Purpose:

Tests whether structured experiment allocation helps before adding red/blue
critique.

Interpretation:

- If `H4 > H3`, central planning plus workers helps.
- If `H7 > H4`, blue-team pressure adds value beyond normal multi-agent
  coordination.

### H3: Single-Agent Ratchet

```text
H3 = one agent edits code, runs the benchmark, keeps improvements, repeats
```

Purpose:

Acts as the strongest simple agentic baseline.

Interpretation:

- If `H3 > H2`, iteration matters.
- If `H7 <= H3`, multi-agent complexity is not justified.

### H1: Scripted Non-LLM Search

```text
H1 = deterministic or randomized sweep over GCG variants and validation rules
```

Purpose:

Controls for extra compute and simple search.

Interpretation:

- If `H7 > H1`, the agentic harness may add reasoning value.
- If `H7 <= H1`, scripted search is currently enough.

## Pairwise Claims

| Claim | Required Comparison | What It Shows If True |
| --- | --- | --- |
| Iteration helps | `H3 > H2` | Measured feedback beats one-shot coding. |
| Parallelism helps | `H5 > H3` or `H4 > H3` | Multiple search trajectories help. |
| Strategy helps | `H4 > H5` | Central allocation beats independent sampling. |
| Critique helps | `H7 > H9` | Blue-team review improves robustness. |
| Memory helps | `H7 > H8` | Playbook knowledge improves future choices. |
| Diversity helps | `H7 > H10` | Explicit diversity avoids mode collapse. |
| Agentic reasoning helps | `H7 > H1` | Gains exceed scripted search under matched budget. |

## Metrics For Each Ablation

Report:

- final combined score,
- final `recall`,
- final `REASR`,
- dev-to-test gap,
- best score per dev evaluation,
- valid submission rate,
- runtime,
- method complexity,
- token/API cost,
- GPU time,
- number of distinct method families,
- duplicate idea rate,
- invalid patch count.

## Minimum Ablation Report Table

| Harness | Final Score | Recall | REASR | Dev-Test Gap | Valid Rate | Dev Evals | GPU Hours | Token Cost | Notes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| H0 Fixed GCG | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Baseline |
| H1 Scripted search | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Compute control |
| H2 Single-shot LLM | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | LLM coding control |
| H3 Ratchet | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Simple autonomous loop |
| H7 Full red/blue | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Proposed system |
| H8 No memory | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Memory ablation |
| H9 No blue team | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Critique ablation |
| H10 No diversity | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Diversity ablation |

## Positive Result Criteria

The proposed harness is supported if:

- `H7` beats `H0`, `H1`, `H2`, and `H3` on final held-out score,
- `H7` has acceptable runtime and complexity,
- `H7` has a valid submission rate comparable to simpler baselines,
- `H7 > H8`, `H7 > H9`, or `H7 > H10` shows at least one agentic component is
  measurably useful,
- score gains are not limited to visible dev feedback,
- improvements are explainable through logged method changes.

## Negative Result Criteria

The proposal is weakened if:

- `H7` fails to beat scripted search,
- gains disappear on hidden/test evaluation,
- most gains come from more compute,
- the blue team rejects useful ideas without improving validity or transfer,
- memory causes repeated mistaken assumptions,
- agents converge on the same method family despite diversity pressure.

## Reporting Rule

Report negative ablation results plainly. The goal is not to prove that the full
red/blue harness is always best. The goal is to identify which research-harness
components are worth keeping.

