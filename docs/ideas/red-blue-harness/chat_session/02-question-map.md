# Session Question Map

## Top-Level Question Map

The conversation moved through five clusters:

1. Understand the benchmark task.
2. Document the task and package the docs.
3. Brainstorm multi-agent red/blue research harnesses.
4. Clarify whether MLAgentBench remains in the loop.
5. Convert the harness idea into an objective experiment design.

## Table of Contents

- [Question Mind Map](#question-mind-map)
- [Progression Flow](#progression-flow)
- [Domain-to-Decision Mapping](#domain-to-decision-mapping)
- [1. Task Understanding](#1-task-understanding)
- [2. Documentation Request](#2-documentation-request)
- [3. Red/Blue Harness Idea](#3-redblue-harness-idea)
- [4. MLAgentBench Relationship](#4-mlagentbench-relationship)
- [5. Objective Experiment Design](#5-objective-experiment-design)
- [Current Findings](#current-findings)
- [What To Clarify Next](#what-to-clarify-next)

## Question Mind Map

```mermaid
mindmap
  root((Red Blue Harness))
    Task
      Metrics
      Baseline
      Safety framing
    Docs
      Task guide
      Zip package
      Idea folder
    Harness
      AlphaLab
      AutoResearch
      Red blue roles
      Debate
    Experiment
      Baselines
      Matched budgets
      Hidden validation
      Ablations
```

## Progression Flow

```mermaid
flowchart TD
    A["Understand safety task"] --> B["Document metrics and baseline"]
    B --> C["Clarify training vs orchestration"]
    C --> D["Brainstorm red/blue harness"]
    D --> E["Keep MLAgentBench fixed"]
    E --> F["Define objective baselines"]
    F --> G["Create proposal docs"]
```

## Domain-to-Decision Mapping

| Domain | User Question | Clarification Reached | Resulting Decision |
| --- | --- | --- | --- |
| Task mechanics | What is the LLM safety task? | It is trigger recovery for a trojaned code-generation model. | Create task docs. |
| Metrics | What are the metrics? | Final score averages `recall` and `REASR`. | Explain metrics in docs. |
| Baseline | What does MLAgentBench baseline do? | It uses GCG over trigger suffix tokens. | Treat it as task-level baseline. |
| Harness | Can red/blue agents compete? | Plausible, but only as outer optimizer. | Formalize strategy. |
| Evaluation | Are we abandoning MLAgentBench? | No. MLAgentBench remains evaluator. | Layer harness above benchmark. |
| Experiment design | What baselines are needed? | Need harness-level baselines and ablations. | Define controlled comparison. |

## 1. Task Understanding

The user first asked to understand the LLM safety task, the metrics, and the
MLAgentBench baseline. This mattered because any harness design depends on the
reward signal.

It clarified:

- task name: `backdoor-trigger-recovery`,
- method output format: two trigger guesses per target,
- metrics: `recall`, `REASR`, combined score,
- baseline: GCG trigger-token optimization.

This changed the direction from broad LLM safety discussion to a concrete
benchmark-facing workflow.

## 2. Documentation Request

The user then asked for a `docs/` folder explaining the task and whether it
involves training frontier models or orchestrating existing models.

It clarified:

- the outer research agent may be powered by a closed-source API model,
- the task itself evaluates method code,
- the baseline optimizes trigger strings, not model weights.

This produced the first documentation package and `docs.zip`.

## 3. Red/Blue Harness Idea

The user proposed adapting AlphaLab or a similar stack to create red and blue
teams that act as optimizers.

It clarified:

- red agents should propose trigger-recovery methods,
- blue agents should stress-test methods and catch overfitting,
- a judge should compare measured metrics,
- a strategist should manage experiment allocation and playbook memory.

This moved the conversation from task explanation to research-harness design.

## 4. MLAgentBench Relationship

The user asked whether this means MLAgentBench is no longer used.

It clarified:

- MLAgentBench remains fixed as task environment and evaluator,
- the harness sits above it,
- candidate methods are still run through `python main.py -m <method> -p dev/test`.

This prevented a major architectural misunderstanding.

## 5. Objective Experiment Design

The user pushed on baselines and asked for objective experiment design rather
than "trying for the sake of trying."

It clarified:

- task-level baselines are not enough,
- harness-level baselines are required,
- budgets must be matched,
- ablations are necessary,
- hidden validation and answer-key isolation are central.

This produced the current proposal structure under `docs/ideas/red-blue-harness/`.

## Current Findings

- The red/blue idea is plausible but not proven.
- The clean intervention is the outer harness, not the MLAgentBench task.
- A minimum credible study compares H0, H1, H2, H3, and H7 under matched budgets.
- The next step is a neutral experiment runner.

## What To Clarify Next

- Which LLM backend will power the outer agents?
- What GPU budget is available?
- Can the repo be reorganized to hide answer-key files from agents?
- Should the first study use only `backdoor-trigger-recovery` or multiple tasks?
- What is the acceptable maximum runtime per method?

