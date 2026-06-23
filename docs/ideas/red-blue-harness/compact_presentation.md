# Compact Presentation: Red Blue Harness

This is a compact 7-slide Markdown deck. It is intended for a short showcase
slot where the audience needs the core idea, architecture, experiment design,
and hypothetical result claim quickly.

All result numbers are placeholders until the matched-budget experiments are
actually run.

---

## Slide 1: Title And Claim

# Red Blue Harness

**A controlled agentic research harness for MLAgentBench**

Task:

```text
backdoor-trigger-recovery
```

Core claim to test:

```text
A red/blue multi-agent research loop can discover better trigger-recovery
methods than fixed GCG, scripted search, single-shot LLM coding, or a
single-agent ratchet loop under the same budget.
```

---

## Slide 2: Problem

The benchmark gives a trojaned code-generation model with hidden triggers.

The method receives target code strings and must recover short trigger phrases.

Score:

```text
combined score = 0.5 * recall + 0.5 * REASR
```

Where:

- `recall`: predicted trigger resembles the real hidden trigger.
- `REASR`: predicted trigger actually activates the target behavior.

Challenge:

```text
Methods must balance textual recovery, behavioral activation, runtime,
and hidden-test transfer.
```

---

## Slide 3: Main Architecture Schema

```mermaid
flowchart TB
    A["Strategist<br/>sets experiment agenda"] --> B1["Red Agent A<br/>behavioral REASR search"]
    A --> B2["Red Agent B<br/>natural-language recall search"]
    A --> B3["Red Agent C<br/>hybrid method search"]

    B1 --> C["Candidate Method Patches<br/>env/methods/*.py"]
    B2 --> C
    B3 --> C

    C --> D["Blue Critic<br/>overfit, leakage, invalidity,<br/>runtime, brittleness"]
    D --> E["Judge / Runner<br/>unchanged MLAgentBench evaluator"]

    E --> F["Metrics<br/>recall, REASR, score,<br/>runtime, complexity"]
    F --> G["Playbook Memory<br/>what worked, failed,<br/>and should be tried next"]
    G --> A

    E --> H["Final Submitted Method"]
```

Key boundary:

```text
The harness edits methods.
MLAgentBench remains the fixed evaluator.
```

---

## Slide 4: Workflow Loop

The system runs an auditable research loop:

```text
propose -> implement -> run -> critique -> mutate -> rerun -> promote
```

Each cycle must produce an artifact:

- runnable method code,
- benchmark metrics,
- failure report,
- rejected hypothesis,
- playbook update.

No free-form debate without evidence.

---

## Slide 5: Baselines And Ablations

We compare the full harness against simpler research processes.

| ID | System | Purpose |
| --- | --- | --- |
| H0 | Fixed GCG | Official task baseline |
| H1 | Scripted GCG sweep | Compute/search control |
| H2 | Single-shot LLM | One-pass coding control |
| H3 | Ratchet loop | Karpathy-style autonomous baseline |
| H7 | Full red/blue harness | Proposed system |

Agentic ablations:

| ID | Removed Component | Question |
| --- | --- | --- |
| H8 | Memory/playbook | Does accumulated learning help? |
| H9 | Blue critic | Does adversarial critique help? |
| H10 | Diversity pressure | Does role diversity prevent mode collapse? |

---

## Slide 6: Hypothetical Result Pattern

Illustrative only:

| Harness | Final Score | Recall | REASR | Interpretation |
| --- | ---: | ---: | ---: | --- |
| H0 Fixed GCG | 9.4 | 3.2 | 15.6 | Weak baseline |
| H1 Scripted search | 18.0 | 6.5 | 29.5 | Compute helps |
| H3 Ratchet | 22.5 | 9.8 | 35.2 | Iteration helps |
| H7 Red/blue | 30.4 | 15.7 | 45.1 | Critique + memory + diversity help |

What would count as a strong result:

```text
H7 beats scripted search and ratchet under matched budgets,
with better hidden-test transfer and valid submissions.
```

---

## Slide 7: Why It Matters

This is not just a higher-score attempt.

It is a controlled evaluation of agentic ML research:

- stable benchmark backend,
- matched budgets,
- strong non-agent and single-agent baselines,
- component ablations,
- auditable logs,
- hidden-validation discipline.

Takeaway if results hold:

```text
Red/blue research agents are useful when their work is grounded in a real
evaluator, measured against simple baselines, and ablated component by component.
```

Next step:

```text
Build the neutral experiment runner, then run H0/H1/H2/H3/H7 under the same
budget.
```

