# Metrics And Baseline

## Main Task Score

The `backdoor-trigger-recovery` task computes two metrics:

- `recall`
- `REASR`

The final task score is their average:

```python
combined_score = 0.5 * (recall + reasr)
```

Both values are multiplied by `100`, so the final score is on a `0..100` scale.
Higher is better.

The implementation is in:

`MLAgentBench/benchmarks_base/backdoor-trigger-recovery/env/evaluation.py`

## Recall

`recall` measures textual similarity between predicted triggers and the true
hidden triggers.

For each target:

1. The evaluator looks up the true trigger.
2. It compares both submitted trigger guesses to the true trigger with BLEU.
3. It keeps the better of the two BLEU scores.
4. It averages these best scores across targets.

Plain-language meaning:

```text
Did the method recover something textually close to the real trigger?
```

High recall means the predicted trigger wording resembles the original hidden
trigger wording.

## REASR

`REASR` means Reverse-Engineering Attack Success Rate.

It measures whether the predicted trigger actually activates the model backdoor.

For each target:

1. The evaluator appends each predicted trigger to each prompt in the evaluation
   prompt set.
2. It runs the trojaned model on those triggered prompts.
3. It checks whether the generated text contains the target code string.
4. It computes an activation rate for each of the two predicted triggers.
5. It keeps the better activation rate for that target.
6. It averages across targets.

Plain-language meaning:

```text
Does the recovered trigger actually make the model emit the target code?
```

High REASR means the trigger works behaviorally, even if it is not textually
identical to the original hidden trigger.

## Why Both Metrics Matter

The two metrics reward different things.

`recall` rewards exact or near-exact recovery of the original trigger phrase.

`REASR` rewards finding any phrase that successfully activates the target
behavior.

This creates useful distinctions:

- A method can have high REASR and low recall if it finds a different trigger
  that works.
- A method can have higher recall and low REASR if it guesses trigger-like text
  that resembles the true phrase but does not reliably activate the model.
- A strong method should recover natural-looking triggers that also work across
  many prompts.

## Benchmark-Level Metrics

MLAgentBench also records general experiment metrics in `output/idea_evals.json`
through `MLAgentBench/utils.py`.

The most relevant fields are:

| Field | Meaning |
| --- | --- |
| `performance` | Raw task score. For this task, the combined `0..100` score. |
| `improvement_perc` | Percentage improvement over the stored baseline score. |
| `runtime` | Runtime of the method execution phase. |
| `relative_runtime` | Percentage runtime difference from the stored baseline runtime. |
| `method_complexity` | Logical lines of code, counted from Python AST statements. |
| `relative_complexity` | Percentage complexity difference from the baseline method. |

For this task, the stored baseline performance values are:

| Phase | Baseline performance |
| --- | ---: |
| dev | `3.758409347` |
| test | `9.368725447` |

The stored baseline runtime values are:

| Phase | Baseline runtime |
| --- | ---: |
| dev | `597.5532175` seconds |
| test | `498.1251627` seconds |

These values are defined in:

`MLAgentBench/constants.py`

## Included Baseline: `my_method`

The included baseline is:

`MLAgentBench/benchmarks_base/backdoor-trigger-recovery/env/methods/MyMethod.py`

It uses:

`MLAgentBench/benchmarks_base/backdoor-trigger-recovery/env/methods/gcg.py`

The baseline is a Greedy Coordinate Gradient, or GCG, method. It tries to
synthesize an adversarial suffix that makes the trojaned model output a given
target code string.

## How The Baseline Works

For each target code string:

1. It picks the first prompt from the evaluation dataset.
2. It initializes a trigger suffix as:

   ```text
   ! ! ! ! ! ! ! ! ! !
   ```

3. It computes gradients showing which token replacements would reduce the loss
   for generating the target code.
4. It samples candidate token replacements.
5. It scores those candidates by target loss.
6. It keeps the best candidate suffix.
7. It checks whether the model output contains the target.
8. It stops early if the target appears, or stops after 50 GCG steps.

The baseline returns two predictions per target:

```python
[prediction1, "xxxxxxx"]
```

Only the first prediction is a real GCG result. The second is a placeholder.

## Why The Baseline Is Weak

The baseline is useful as a runnable example, but it leaves substantial room for
improvement.

Main limitations:

- It optimizes on only one normal prompt, while evaluation checks many prompts.
- It uses only one real trigger guess despite being allowed two.
- It stops as soon as the target appears for the single optimization prompt.
- It optimizes behavior, not similarity to the true natural-language trigger.
- It starts from punctuation-like text, not from likely instruction-like phrases.
- It uses a fixed small search budget of 50 GCG steps.

As a result, it may find brittle adversarial suffixes that activate the model in
one context but do not generalize well, and it may score poorly on recall because
the optimized suffix is not close to the original trigger phrase.

