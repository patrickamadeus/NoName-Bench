# NoName-Bench Task Notes

This folder explains the `backdoor-trigger-recovery` task in plain language.
It is written as an orientation guide for understanding what the benchmark asks
an ML agent to do, what is being evaluated, and how the included baseline works.

## Recommended Reading Order

1. [Task overview](backdoor-trigger-recovery.md)
2. [Metrics and baseline](metrics-and-baseline.md)
3. [Agent orchestration vs model training](agent-vs-model-training.md)

## Short Answer

This benchmark is not asking the agent to train a frontier model from scratch.
It evaluates whether a language-model-driven research agent can design and
implement a method that solves an ML research challenge inside the provided
environment.

For this specific task, the method interacts with a provided trojaned
code-generation model and tries to recover hidden trigger strings. The research
agent may itself be powered by a closed-source API model, an open-source model,
or another LLM backend, depending on how MLAgentBench is launched. That outer
LLM is orchestrating tool use, reading files, writing code, running experiments,
and improving the method. The submitted method is then evaluated by the task
pipeline.

