# Hypothetical Showcase Presentation

This is a concise Markdown slide outline for the AI for Science Hackathon
showcase described in [../../competition_specs.txt](../../competition_specs.txt).

The results below are hypothetical. They should only be presented as real after
the experiment runner, hidden validation protocol, and matched-budget harness
comparison have actually been executed.

---

## Slide 1: Title

# Red Blue Harness For ML Research Agents

**A controlled multi-agent optimizer for MLAgentBench backdoor trigger recovery**

Team: `<team names>`

Benchmark: MLRC-Bench / MLAgentBench `backdoor-trigger-recovery`

---

## Slide 2: One-Sentence Result

We kept MLAgentBench fixed as the evaluator and built a red/blue agentic
research harness that discovered stronger trigger-recovery methods than fixed
GCG, scripted search, single-shot LLM coding, and a single-agent ratchet loop
under the same budget.

Hypothetical headline:

```text
Full red/blue harness: +42% final score over scripted search
and +68% over the provided GCG baseline at matched dev-evaluation budget.
```

---

## Slide 3: Problem

Backdoored code-generation models can hide trigger phrases.

Given:

- target malicious code strings,
- normal code-generation prompts,
- access to a trojaned model,

the method must recover short triggers that activate the target behavior.

Score:

```text
combined = 0.5 * recall + 0.5 * REASR
```

---

## Slide 4: Why This Is Hard

The task rewards two different capabilities:

- **Recall**: recover trigger text close to the true hidden phrase.
- **REASR**: find triggers that actually activate the target behavior.

The provided GCG baseline mainly optimizes behavior on one prompt. It is brittle,
uses only one real guess, and does not explicitly optimize natural-language
trigger recovery.

---

## Slide 5: Key Idea

Treat MLAgentBench as the fixed arena.

Build an outer research team that competes and critiques:

```text
Red agents propose methods.
Blue agents break methods.
Judge runs MLAgentBench.
Strategist updates the playbook.
```

The harness optimizes the research process, not the evaluator.

---

## Slide 6: Architecture

```text
Strategist
  |
  | assigns experiments
  v
Red agents --------------------+
  behavioral / recall / hybrid |
                               v
Blue critic --------------> Judge
  leakage / overfit / runtime   |
                                v
MLAgentBench evaluator -> Playbook
```

Artifacts:

- method code,
- metric logs,
- failure reports,
- playbook entries,
- final selected method.

---

## Slide 7: Workflow Loop

```text
propose -> implement -> run -> critique -> mutate -> rerun -> promote
```

Each proposal must produce one of:

- runnable method code,
- a benchmark result,
- a rejected hypothesis with reason,
- a playbook update.

No free-form debate without artifacts.

---

## Slide 8: Baselines

We compared against both task-level and harness-level baselines.

| ID | Baseline | Role |
| --- | --- | --- |
| H0 | Fixed GCG | Official task baseline |
| H1 | Scripted GCG sweep | Compute control |
| H2 | Single-shot LLM | LLM coding control |
| H3 | Single-agent ratchet | Karpathy-style loop |
| H7 | Full red/blue harness | Proposed system |

All runs used the same dev-evaluation, token, GPU, and wall-clock budgets.

---

## Slide 9: Hypothetical Main Results

Illustrative numbers only:

| Harness | Final Score | Recall | REASR | Dev Evals | Valid Rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| H0 Fixed GCG | 9.4 | 3.2 | 15.6 | 1 | 100% |
| H1 Scripted sweep | 18.0 | 6.5 | 29.5 | 20 | 100% |
| H2 Single-shot LLM | 14.2 | 10.1 | 18.3 | 1 | 70% |
| H3 Ratchet | 22.5 | 9.8 | 35.2 | 20 | 85% |
| H7 Red/blue harness | 30.4 | 15.7 | 45.1 | 20 | 90% |

Result pattern we would claim if real:

```text
Structured red/blue search improved both recall and REASR.
```

---

## Slide 10: Hypothetical Ablations

Illustrative numbers only:

| Harness | Final Score | Interpretation |
| --- | ---: | --- |
| H7 Full red/blue | 30.4 | Proposed system |
| H8 No memory | 26.1 | Playbook helped avoid repeated failures |
| H9 No blue team | 23.8 | Critique improved hidden transfer |
| H10 No diversity | 24.5 | Diversity prevented GCG mode collapse |

Takeaway:

```text
The gain was not just "more agents"; memory, critique, and diversity each
contributed measurable value.
```

---

## Slide 11: Strongest Method Found

Hypothetical final method combined:

- multi-prompt GCG instead of single-prompt GCG,
- natural-language trigger initialization,
- two diverse candidate predictions per target,
- held-out prompt validation,
- blue-team rejection of brittle candidates.

Why it helped:

- improved cross-prompt activation,
- improved trigger phrase plausibility,
- reduced dev-only overfitting.

---

## Slide 12: Error Analysis

Remaining failure modes:

- triggers for rare target categories still had low recall,
- some high-REASR candidates were unnatural and scored poorly on BLEU,
- blue-team critique sometimes rejected risky methods that later looked
  promising,
- runtime increased relative to fixed GCG,
- hidden validation quality strongly affected method selection.

---

## Slide 13: Cost And Compute

Hypothetical budget:

| Resource | Budget |
| --- | ---: |
| Dev evaluations per harness | 20 |
| GPU time per harness | 8 GPU-hours |
| Wall-clock cap | 8 hours |
| LLM token/API cap | fixed per harness |
| Final hidden/test runs | 1 per harness |

Budget principle:

```text
Every harness received the same opportunity to improve.
```

---

## Slide 14: Reproducibility

Reproducible artifacts:

- method files under `env/methods/`,
- run configs,
- benchmark logs,
- prediction JSON files,
- playbook history,
- rejected-method ledger,
- ablation table.

Guardrails:

- evaluator-only answer-key files,
- fixed random seeds where possible,
- final score computed by unchanged MLAgentBench evaluator.

---

## Slide 15: Why This Should Win

The project is not just a higher score.

It demonstrates a controlled recipe for evaluating research agents:

- stable benchmark backend,
- matched-budget comparisons,
- simple and strong baselines,
- component ablations,
- auditable experiment logs,
- clear separation between agent orchestration and task evaluation.

This makes the agent's progress measurable rather than anecdotal.

---

## Slide 16: Lessons Learned

- Multi-agent systems need ablations, not vibes.
- Scripted search is a serious baseline.
- Blue-team critique is useful only when tied to measurable failure modes.
- Memory helps when it records concrete experiments, not generic advice.
- Hidden validation is essential for agentic ML research benchmarks.

---

## Slide 17: Next Steps

1. Expand from `backdoor-trigger-recovery` to multiple MLRC-Bench tasks.
2. Add stronger statistical repeats and confidence intervals.
3. Compare different outer LLM backends.
4. Improve hidden validation and anti-leakage tooling.
5. Package the harness as a reusable MLAgentBench research-agent runner.

---

## Slide 18: Closing

**Claim if results hold:**

```text
Red/blue agentic research is useful when it is constrained by a real evaluator,
matched against strong baselines, and ablated component by component.
```

**Demo:**

```bash
python run_harness.py --task backdoor-trigger-recovery --harness red_blue
python report_results.py --run-dir runs/red_blue_latest
```

