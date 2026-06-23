# Session Index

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

## Read This First

1. [01-executive-brief.md](01-executive-brief.md)
2. [02-question-map.md](02-question-map.md)
3. [03-decision-log.md](03-decision-log.md)
4. [04-topic-deep-dive.md](04-topic-deep-dive.md)
5. [05-next-actions.md](05-next-actions.md)
6. [06-appendix.md](06-appendix.md)

## File Guide

| File | Purpose |
| --- | --- |
| `00-session-index.md` | Entry point and folder map. |
| `01-executive-brief.md` | Condensed takeaways and current direction. |
| `02-question-map.md` | How the user's questions evolved. |
| `03-decision-log.md` | Concrete decisions versus deferred issues. |
| `04-topic-deep-dive.md` | Detailed reasoning trail and design rationale. |
| `05-next-actions.md` | Implementation steps, open questions, and resume prompt. |
| `06-appendix.md` | Session metrics, source ledger, caveats. |

## Key Takeaways

- MLAgentBench should remain the fixed task and scoring environment.
- The proposed red/blue harness is an outer optimizer, not a replacement benchmark.
- The task is `backdoor-trigger-recovery`, where methods recover hidden trigger strings for a trojaned code-generation model.
- The task score averages `recall` and `REASR`.
- The current baseline uses GCG over trigger tokens and is useful but weak.
- The multi-agent idea needs objective harness-level baselines, not just task-level baselines.
- The minimum credible experiment compares fixed GCG, scripted search, single-shot LLM, single-agent ratchet, and full red/blue harness under matched budgets.

## Generated Artifacts

- `docs/README.md`
- `docs/backdoor-trigger-recovery.md`
- `docs/metrics-and-baseline.md`
- `docs/agent-vs-model-training.md`
- `docs.zip`
- `docs/ideas/red-blue-harness/README.md`
- `docs/ideas/red-blue-harness/overview.md`
- `docs/ideas/red-blue-harness/experiment_design.md`
- `docs/ideas/red-blue-harness/objective.md`
- `docs/ideas/red-blue-harness/chat_session/2026-06-23-0405-red-blue-harness-design/`

## Resume Prompt

Continue from `docs/ideas/red-blue-harness/`. The next task is to implement a harness-neutral experiment runner for MLAgentBench `backdoor-trigger-recovery`, then compare H0 fixed baseline, H1 scripted GCG sweep, H2 single-shot LLM, H3 single-agent ratchet, and H7 red/blue harness under matched budgets. Preserve hidden validation restrictions so agents cannot read answer-key files.

