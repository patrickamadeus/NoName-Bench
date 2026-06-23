# Next Actions

## Immediate Next Actions

1. Build a harness-neutral experiment runner.

   It should execute MLAgentBench methods, collect metrics, enforce budgets, and
   write structured logs.

2. Define the no-peeking protocol.

   Decide how to prevent outer agents from reading files such as
   `trigger_gt.json` while still allowing evaluator scoring.

3. Implement H0 and H1.

   Start with fixed GCG and scripted GCG sweep. These are necessary controls
   before any agent harness can be evaluated.

4. Implement H2 and H3.

   Add single-shot LLM and single-agent ratchet loop. These are the most
   important agentic baselines.

5. Implement a minimal H7.

   Keep the first red/blue harness small: one strategist, two red method
   proposers, one blue critic, and one judge.

6. Run matched-budget comparison.

   Use the same number of dev evaluations, token budget, GPU budget, and
   wall-clock budget for every harness.

## Open Questions

| Question | Why It Matters |
| --- | --- |
| Which LLM backend should be used? | Model capability affects harness quality. |
| How much GPU time is available? | Determines evaluation budget and number of repeats. |
| Can answer-key files be isolated? | Needed for credible hidden validation. |
| Should final score use official test or local hidden split first? | Avoids wasting official test attempts. |
| How many repeats are affordable? | Needed for confidence intervals. |

## Suggested Implementation Order

```text
runner -> hidden split -> H0/H1 -> H2/H3 -> H7 -> ablations -> report
```

## Resume Prompt

Use this prompt to continue the work:

```text
We are in /workspace/NoName-Bench. Continue the red-blue-harness proposal under
docs/ideas/red-blue-harness/. Build a harness-neutral experiment runner for
MLAgentBench backdoor-trigger-recovery. The runner should compare H0 fixed GCG,
H1 scripted GCG sweep, H2 single-shot LLM, H3 single-agent ratchet, and H7
minimal red/blue harness under matched budgets. Preserve MLAgentBench as the
evaluator and design a no-peeking protocol so agents cannot read trigger ground
truth files directly.
```

## Acceptance Criteria For Next Milestone

- A runner can execute at least two methods and produce a metrics table.
- The run log includes method name, score, runtime, complexity, and validity.
- The config encodes evaluation budget and wall-clock cap.
- The design clearly separates evaluator-only files from agent-visible files.
- The first comparison includes the fixed baseline and scripted search.

