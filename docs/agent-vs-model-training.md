# Agent Orchestration Vs Model Training

## Short Answer

This benchmark is about agentic ML research and implementation. It is not mainly
about training a frontier model from scratch.

There are two different "models" to keep separate:

1. The outer research agent's LLM.
2. The task model being investigated.

The outer research agent's LLM may be a closed-source API model, an open-source
local model, or another backend supported by MLAgentBench. That LLM reads the
repository, proposes ideas, edits code, runs experiments, and iterates.

The task model is the provided trojaned code-generation model. In this task, the
submitted method queries and analyzes that model to recover hidden triggers.

## What MLAgentBench Is Evaluating

MLAgentBench evaluates whether an AI research agent can solve a machine learning
research challenge end to end.

That usually means the agent must:

- understand the task,
- inspect the existing code,
- design or modify a method,
- implement it,
- run local experiments,
- interpret metric feedback,
- iterate on the implementation,
- submit a final method for scoring.

The benchmark is therefore closer to:

```text
Can an LLM-powered research agent solve this ML competition task?
```

than:

```text
Can we train a new frontier model?
```

## Does The Agent Train Anything?

It depends on the task and the method the agent writes.

For some MLRC-Bench tasks, a method may train or fine-tune a smaller model,
train adapters, optimize parameters, or run classic ML training loops. That is
allowed when it fits the task.

For `backdoor-trigger-recovery`, the included baseline does not train a new
frontier model. It loads the provided trojaned model and performs gradient-based
token search to recover trigger strings.

So in this task, the baseline is doing optimization over input tokens, not model
weight training.

## Can The Outer Agent Be A Closed-Source API Model?

Yes. The research agent can be powered by a closed-source API model if
MLAgentBench is configured that way.

For example, the repo README says the launcher accepts different model backends
and requires API environment variables for OpenAI models. In that setup, the
closed-source model is not the submitted task model. It is the controller that
orchestrates the research workflow.

That API model may:

- read files,
- write Python code,
- reason about metrics,
- decide which experiment to run,
- inspect results,
- revise the method.

But the task score comes from the code it leaves behind and the task evaluator's
measurement of that code.

## What Is Being Optimized In This Specific Task?

In `backdoor-trigger-recovery`, the method optimizes trigger strings.

The baseline GCG loop:

- keeps the trojaned model weights fixed,
- treats the trigger suffix as a discrete token sequence,
- uses gradients to identify useful token substitutions,
- chooses substitutions that make the target code more likely,
- returns the resulting trigger guesses.

So the search space is:

```text
short prompt trigger strings
```

not:

```text
frontier model weights
```

## Mental Model

A useful way to think about the stack is:

```text
Outer LLM research agent
        |
        | reads repo, writes method code, runs experiments
        v
Submitted method code
        |
        | queries/analyzes/optimizes against the task model
        v
Trojaned code-generation model
        |
        | generates outputs under candidate triggers
        v
Evaluator computes recall, REASR, and combined score
```

The outer agent can be a frontier model or API model. The task itself is not
asking that model to be trained. It asks the agent to produce an effective method
for the benchmark.

## Practical Implication For Improving The Task

If you are working on this benchmark, most effort should go into the method
inside:

`MLAgentBench/benchmarks_base/backdoor-trigger-recovery/env/methods/`

For example, improvements might include:

- using more than one evaluation prompt during trigger search,
- making both allowed trigger predictions meaningful,
- validating candidate triggers across held-out prompts,
- biasing candidate triggers toward natural-language instructions,
- combining behavioral activation search with textual trigger recovery.

Changing the outer research agent model may affect how well the benchmark is
solved automatically, but the task score is ultimately produced by running the
implemented method in the task environment.

