# Model Migration: Replacing a Deprecated Model with Evals

**Status (December 31, 2026): in progress.** Traces for GPT-4o and all three candidates are generated. Human annotation, the per-category scorecard, and the final model decision are pending.

In October 2026, OpenAI announced that `gpt-4o` and `gpt-4o-mini` would shut down in the API on January 14, 2027. Tabula Health used both: `gpt-4o` to generate patient personas, and `gpt-4o-mini` as the LLM judge that scores their clinical coherence.

The quick fix is to change the model name to the vendor's recommended replacement. This document covers what I did instead, what I've learned so far, and what I'd do differently.

## What I've learned so far

- **The judge needs migrating too.** On the same 12 traces, the new judge scored about 15 points higher than the old one. Swapping it without checking would have looked like a quality improvement.
- **A model failure can be an integration failure.** `gpt-6-luna` first failed 3 of 12 test cases because my tool schema was missing a field. With the field defined, it passed all 12.
- **An old baseline is not a control.** To isolate the effect of changing the model, the old model has to run on the same prompt and test cases as its replacements.

---

## The approach

| Decision | Choice | Why |
|----------|--------|-----|
| **What to measure** | The 10 failure codes in the [existing taxonomy](FAILURE_TAXONOMY.md) | They came from reviewing real output, so they describe how this product actually fails. New models can fail in new ways, so the review also leaves room for new codes |
| **How to decide** | Per failure category, not one average score | An average can hide a serious regression, such as more diagnosis errors offset by better patient names |
| **Generator candidates** | `gpt-6-luna`, `gpt-6-luna-healthcare`, `claude-sonnet-5` | The vendor's recommended replacement, its healthcare variant, and a model from another provider |
| **Judge candidate** | `gemini-3.5-flash-lite` | It shares no model family with the generator candidates, which reduces the risk of a judge favoring its own family |
| **How to switch** | One adapter for three providers, configured by environment variables | Changing or reverting a model doesn't require a code change |
| **If time runs out** | Fall back to `gpt-6-luna` | Agreed before seeing results, so the shutdown date never depended on the comparison finishing |

The test set is 12 prompts across seven categories: diabetes, pregnancy, complex elderly, pediatric, mental health, emergency, and edge cases. All providers use the same prompt and tool schema.

---

## Step 1: Check the judge

The judge is the measuring instrument. If it changes at the same time as the generator, a change in score could come from either one.

I ran the old and new judges on the same 12 human-annotated traces:

| | `gpt-4o-mini` (old) | `gemini-3.5-flash-lite` (new) |
|---|---|---|
| Average score (out of 100) | 71.9 | 86.9 |
| Traces scored higher than the other judge | 2 | 10 |

The new judge is more lenient overall, but not simply worse. In one trace, a patient with a severe allergic reaction had been given only diphenhydramine. The human reviewer noted the missing EpiPen. The new judge flagged the missing epinephrine and scored the trace 70. The old judge missed it and scored the trace 89.

**What this means:** scores from the two judges can't be compared with each other, and neither should pick the winner. The decision will rest on human pass/fail verdicts and failure codes, not the judge's 0–100 score, which is a weighted average of five ratings and hides what went wrong. This was a spot check: the existing annotations are mostly free-text notes, so I haven't calculated true positive and true negative rates.

---

## Step 2: Make the candidates run

Two candidates rejected the request format that worked for GPT-4o:

| Model | What failed | Fix |
|-------|-------------|-----|
| `gpt-6-luna` | Forced tool calls through Chat Completions were rejected | Set `reasoning_effort: "none"`, which older models reject |
| `claude-sonnet-5` | The `temperature` parameter was rejected | Omit it for this model |

**The third problem looked like poor model reliability.** In the first run, both Luna models failed the same 3 of 12 cases, while GPT-4o passed them all. The validation errors pointed to my integration: the prompt asked for social factors, but the tool schema never defined that field. Luna guessed a list where the app expected an object.

After I defined the field, both Luna models passed all three cases. GPT-4o improved too. It had been returning nothing for a patient with housing insecurity and past IV drug use, and it now records both. The old model had been hiding the gap, not handling it.

I then regenerated the traces for all four models, so they share the same schema.

The API changes also affect the comparison. Luna was tested with reasoning turned off, and Sonnet 5 ran at its default temperature while the other models used 0.2. The results describe each model **in this integration**, not its best possible performance.

---

## Step 3: Generate the traces

| | `gpt-4o` (control) | `gpt-6-luna` | `gpt-6-luna-healthcare` | `claude-sonnet-5` |
|---|---|---|---|---|
| Personas accepted by the app | 12/12 | 12/12 | 12/12 | 12/12 |
| Average time to a coded persona | 6.6s | 7.8s | 7.6s | 17.2s |
| Clinical quality, human-annotated | Pending | Pending | Pending | Pending |

Every model ran the same 12 cases, prompt, and tool schema. Times include the model call and terminology lookup. Each case was run once per model, so treat small differences as noise.

All four models produced a valid persona every time, so reliability doesn't separate them in this sample. In separate checks before this run, 2 of 16 Sonnet 5 requests ended in a connection error. I don't know the cause, so I'll keep watching for it. Speed does differ: Sonnet 5 took more than twice as long as the others. I haven't compared cost yet.

---

## Step 4: Annotate the traces

The existing failure codes came from GPT-4o. If I only checked for those, I could miss problems that are specific to a new model. For each trace, I'll:

1. Write a free-text note about what is wrong, before looking at the list of codes.
2. Record a pass or fail verdict.
3. Assign existing codes where they fit, and mark anything else as a new failure.

The [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/) recommends re-running error analysis after a model switch. This is a lighter version: 48 traces, 12 per model. That is enough to surface large differences and new kinds of failure, but not to measure precise failure rates.

---

## What I'd do differently

**Run the outgoing model as a control from the start.** My existing GPT-4o baseline used an earlier prompt and different test cases. It gave me the failure categories, but it couldn't show whether a change came from the model or the prompt. Running GPT-4o on the same 12 cases with the current prompt makes that comparison possible, and it has to happen before the old model shuts down.

**Match the decision rule to the sample size.** "No regression in any category" sounds rigorous, but with 12 traces, a single failure moves a category by about 8 percentage points. In a sample this small, a large gap is a signal and a small one is a reason to read the traces.

**Count failed generations as results.** A persona that never gets created can't be annotated, so it can drop out of a quality score and make a model look better than it is. I'm reporting generation failures next to clinical quality.

---

## Decision: pending

| Remaining step | Status |
|----------------|--------|
| Run GPT-4o on the same 12 cases with the current prompt | Done |
| Annotate all 48 traces, including any new failure types | Not started |
| Investigate Luna's three schema failures | Done |
| Build the per-category scorecard, including generation failures | Script ready |
| Choose the generator and judge, then switch production | Pending |

The fallback is still `gpt-6-luna`. It now passes all 12 cases, but its clinical quality hasn't been reviewed yet.

I'll update this document with the scorecard, the decision, and the reasoning behind it.

### After the migration

- **Use code for objective failures.** Rules can catch repeated patient names and out-of-range lab values, which leaves human review for clinical judgment.
- **Replace the broad judge with narrow ones.** Each will answer one pass/fail question, starting with incomplete lab panels and diagnosis errors.
- **Validate each judge against human labels.** The FAQ suggests 100 to 200 labeled examples per failure type. My 12-trace check shows that the two judges differ, not that either one is accurate.

---

## A checklist for your own migration

**When the deprecation is announced**
1. List every use of the model, including judges, scripts, and background jobs.
2. Run the old model on your current prompt and a fixed test set, and save the outputs. You can't do this after shutdown.
3. Choose a fallback, a date for using it, and the minimum reliability it must meet.

**Before comparing models**

4. Compare the old and new judges on the same human-reviewed examples.
5. Put model selection behind configuration, and record the model with every trace.
6. Test the real request format against each candidate. Expect parameter differences, and check that the schema defines every field the prompt asks for.

**When comparing**

7. Use the same prompt and test cases for every model, including the old one.
8. Read the error behind each failed generation before blaming the model. Then report failures, quality by failure category, speed, and cost separately.
9. Read the outputs, and look for new kinds of failure as well as known ones. With a small sample, use the numbers to decide where to look.

**After deciding**

10. Write down the decision and its limitations, and keep the test set for next time.

---

*Related: [Failure Taxonomy](FAILURE_TAXONOMY.md) · [Error Analysis](ERROR_ANALYSIS.md) · [Eval Framework](EVAL_FRAMEWORK.md). The evaluation approach follows [Hamel Husain and Shreya Shankar's AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/).*
