# Executive Brief

## Session Context

- Date: 2026-06-23
- Participants: User and Codex
- Source: Visible chat conversation in `/workspace/NoName-Bench`
- Purpose: Understand the LLM safety task, document it, brainstorm a red/blue multi-agent research harness, and turn the idea into an objective experiment plan.
- Starting question: What is the LLM safety task, how are its metrics computed, and how does the MLAgentBench baseline approach it?
- Final state: Documentation was created under `docs/`; a `docs.zip` archive was produced; the red/blue harness proposal was formalized under `docs/ideas/red-blue-harness/`.
- Related projects: MLAgentBench, MLRC-Bench, AlphaLab, Karpathy AutoResearch, RedDebate, Red Team Game/GRTS, Self-RedTeam.
- Generated artifacts: Task docs, zipped docs, idea strategy docs, compiled chat session package.
- Source basis: Visible conversation, local repository inspection, and web research performed during the session.

## Brief

- The task under discussion is MLAgentBench `backdoor-trigger-recovery`, an LLM safety benchmark for recovering hidden trigger phrases in a trojaned code-generation model.
- The task method receives target code strings and must return exactly two trigger guesses per target.
- The final task score averages `recall`, which measures similarity to ground-truth trigger text, and `REASR`, which measures whether predicted triggers activate the target behavior.
- The included baseline uses Greedy Coordinate Gradient search over input trigger tokens. It optimizes against one prompt, returns one real candidate plus one placeholder, and is therefore a weak but useful baseline.
- The user asked whether an AlphaLab-like or Karpathy AutoResearch-like harness could use parallel agents, red/blue competition, and debate to improve this benchmark.
- The answer developed during the session was: yes, but MLAgentBench should remain fixed as the evaluator. The red/blue system should sit above it as an optimizer over candidate methods.
- The key methodological correction was that the project needs harness-level baselines, not just task-level JSON baselines. Otherwise the experiment is just "trying agents."
- The proposed objective experiment compares fixed GCG, scripted search, single-shot LLM, single-agent ratchet, AlphaLab-style Strategist/Worker, and red/blue ablations under matched budgets.
- The most important risks are dev overfitting, answer-key leakage, compute confounding, multi-agent mode collapse, and debate that does not produce runnable artifacts.
- The next implementation step should be a harness-neutral experiment runner before building the full red/blue system.

