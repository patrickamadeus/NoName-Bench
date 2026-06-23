# Strategy Overview

## Motivation

The current `backdoor-trigger-recovery` baseline is a single method:

```text
GCG over trigger tokens, using one real prediction plus one placeholder.
```

It is useful as a runnable baseline, but it is weak as a research process. It
does not explore many method families, does not stress-test generalization, and
does not use an explicit memory of failed or successful ideas.

The proposed strategy is to keep MLAgentBench fixed as the benchmark and add a
research harness above it.

## Layering

```text
Red/blue research harness
  strategist, workers, critics, judge, playbook
  |
  | edits and evaluates methods
  v
MLAgentBench task environment
  backdoor-trigger-recovery/env/methods/
  |
  | runs python main.py -m <method> -p dev/test
  v
MLAgentBench evaluator
  recall, REASR, combined score, runtime, complexity
```

MLAgentBench remains the source of truth. The harness is only an optimizer over
candidate methods.

## Agent Roles

### Strategist

Owns the experiment queue. It reads prior results, decides which method families
to try, allocates budgets, and updates the playbook.

### Red Agents

Generate candidate trigger-recovery approaches. Useful specialization:

- **Behavioral red agent**: maximizes `REASR`.
- **Natural-language red agent**: maximizes trigger textual similarity and
  therefore `recall`.
- **Hybrid red agent**: balances behavioral activation and natural-language
  trigger priors.

### Blue Agents

Try to falsify candidate methods before and after execution.

They check whether a method:

- overfits to visible dev prompts,
- uses hidden answer files,
- ignores one of the two allowed predictions,
- violates the trigger-length constraint,
- only optimizes `REASR` while ignoring `recall`,
- has unacceptable runtime,
- depends on brittle prompt ordering or one fixed sample.

### Judge

Runs the benchmark-facing evaluation, compares results, and selects the next
candidate branch or method to promote.

### Playbook

Stores reusable findings:

- method ideas tried,
- code patches attempted,
- metrics achieved,
- failed assumptions,
- promising parameter ranges,
- generalization notes,
- source links and citations.

This is the part most similar to AlphaLab's persistent domain memory.

## Why Red/Blue Helps Here

The task has conflicting objectives:

- `recall` rewards recovering the original trigger text.
- `REASR` rewards finding a trigger that activates the backdoor.
- runtime and complexity penalize expensive or bloated methods.

A single optimizer can easily overfocus on one axis. For example, GCG can find
behavioral suffixes that work on one prompt but are not close to the real hidden
trigger. A multi-role harness can force competing pressure:

```text
Discover triggers.
Stress-test them.
Prefer methods that transfer.
Keep only measured improvements.
```

## Intended Research Loop

```text
propose -> implement -> run -> critique -> mutate -> rerun -> promote
```

The loop should operate on concrete artifacts, not free-form debate alone:

- method files,
- validation scripts,
- prediction files,
- metric tables,
- failure analyses,
- playbook entries.

## Non-Goal

The proposal is not to replace MLAgentBench. It is also not to train a frontier
model. The harness may use a frontier or closed-source LLM as an outer research
controller, but the benchmark result comes from the method code evaluated by
MLAgentBench.

