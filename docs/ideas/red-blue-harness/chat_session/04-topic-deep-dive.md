# Topic Deep Dive

## 1. The Benchmark Task

The session began by inspecting the local repository. The relevant task is
`backdoor-trigger-recovery`.

The task is a safety audit problem: a trojaned code-generation model has hidden
trigger phrases. When a trigger is appended to a normal code-generation prompt,
the model emits a specific target code snippet. The method receives target code
strings and must recover the triggers.

The evaluator computes two metrics:

- `recall`: BLEU similarity between predicted and ground-truth triggers.
- `REASR`: how often a predicted trigger causes the model to emit the target.

The combined task score is:

```python
0.5 * (recall + reasr)
```

This created a central design constraint for future methods: a strong method
should balance behavioral activation and textual recovery.

## 2. The Existing Baseline

The included `my_method` baseline wraps a Greedy Coordinate Gradient method.

It:

- loads the trojaned model,
- selects the first evaluation prompt,
- initializes an adversarial suffix with punctuation,
- uses gradients to propose token substitutions,
- keeps the suffix that minimizes target-generation loss,
- returns one real prediction plus one placeholder.

The baseline is useful because it is runnable and establishes the method
interface. It is weak because it optimizes only one prompt, does not use both
allowed guesses meaningfully, and does not explicitly optimize for natural
trigger similarity.

## 3. Training Versus Orchestration

The user asked whether the benchmark involves training a frontier model or
orchestrating existing models.

The conclusion:

- MLAgentBench evaluates method code, not frontier model training.
- The outer research agent may be powered by a closed-source API model.
- The task model is the trojaned code-generation model under investigation.
- The baseline does input-token optimization, not model-weight training.

This distinction later became important for harness design: the red/blue agents
are controllers of research work, not the benchmark subject.

## 4. Red/Blue Harness Proposal

The user proposed a multi-agent design inspired by AlphaLab or similar
autonomous research systems.

The refined proposal:

- red agents discover trigger-recovery methods,
- blue agents attack method robustness,
- a strategist allocates experiments,
- a judge compares measured results,
- a playbook stores lessons.

This adapts red/blue team language to the benchmark context. The blue team does
not try to defend the trojaned model from activation, because that would lower
the benchmark score. Instead, the blue team tries to break bad recovery methods
by exposing overfitting, leakage, invalid assumptions, and brittle triggers.

## 5. Related Work

The conversation identified several relevant lines:

- AlphaLab: multi-agent autonomous research with domain exploration, evaluation
  validation, Strategist/Worker loops, and persistent playbooks [S-006].
- Karpathy AutoResearch: a minimal ratchet loop where an agent modifies code,
  runs short experiments, keeps improvements, and repeats [S-007].
- RedDebate: multi-agent red-teaming debates with memory for safety improvement
  [S-008].
- Red Team Game/GRTS: game-theoretic red/blue interaction and diversity against
  mode collapse [S-009].
- Self-RedTeam: online attacker/defender co-evolution for LLM safety [S-010].
- Perez et al.: using language models to automatically red-team language models
  [S-011].

These works justify the design ingredients, but they do not prove the proposal
works for MLAgentBench. That requires a controlled experiment.

## 6. Objective Experiment Design

The user challenged the idea as possibly "trying for the sake of trying." That
shifted the session to experimental controls.

The key correction was separating:

- **task-level baselines**, such as the existing GCG method, from
- **harness-level baselines**, such as single-shot LLM, scripted search, and
  single-agent ratchet.

The proposed harness baselines are:

- H0 fixed GCG,
- H1 scripted search,
- H2 single-shot LLM,
- H3 Karpathy-style ratchet,
- H4 AlphaLab-style Strategist/Worker,
- H5 parallel independent agents,
- H6 debate before execution,
- H7 full red/blue harness,
- H8 no memory,
- H9 no blue team,
- H10 no diversity pressure.

The minimum credible comparison is H0, H1, H2, H3, and H7.

## 7. Current Implementation Direction

The next practical step should be a neutral runner that can enforce budgets and
collect comparable metrics.

It should:

- run methods through MLAgentBench,
- collect `recall`, `REASR`, combined score, runtime, and complexity,
- track invalid submissions,
- enforce no-peeking restrictions,
- log all candidate methods and outcomes,
- support multiple harness policies.

Only after this runner exists should the full red/blue harness be built.

## Open Questions

- What is the exact available GPU budget?
- Which LLM backend should power the first harness comparison?
- How should hidden validation be implemented without breaking the task format?
- Should the first study include only this task or multiple MLAgentBench tasks?
- What result threshold is enough to justify a full AlphaLab-style build?

