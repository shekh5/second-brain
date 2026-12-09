---
type: concept
tags: [llm, machine-learning, prompting]
sources: [introducing-flan]
created: 2026-12-09
updated: 2026-12-09
---

# Zero-shot prompting (and few-shot)

**In one line:** getting a language model to do a task with no extra training, just by writing the
task as text for it to complete — with no examples (**zero-shot**) or a handful of examples
(**few-shot**) in the prompt.

## How it works
The task is phrased to look like text the model may have seen in training, and the model finishes
it (src: [[introducing-flan]]). Sentiment example:

```
 Prompt:  The movie review 'best RomCom since Pretty Woman' is ___
 Model:   positive          (choose between "positive" / "negative")
```
Few-shot adds a few solved examples before the real one (note: general knowledge, not from a source).

## Why it matters / when to use it
No labelled training data and no extra weights per task — unlike [[fine-tuning]] (src: [[introducing-flan]]).
It's the normal way agents and chat models are used today; an [[instruction-tuning|instruction-tuned]]
model makes zero-shot work much better because you can just state the task plainly
(src: [[introducing-flan]]).

## Trade-offs
| Pro | Con |
|---|---|
| No training, no per-task model copies (src: [[introducing-flan]]) | Needs careful **prompt engineering** to make the task look like training data (src: [[introducing-flan]]) |
| Works well on some tasks (src: [[introducing-flan]]) | Fails on others — GPT-3's creators found poor results on natural language inference (NLI: deciding whether one sentence follows from another) (src: [[introducing-flan]]) |
| | An unintuitive way for people to talk to a model (src: [[introducing-flan]]) |

## Real-world examples
- GPT-3 zero-shot and few-shot prompting — the baseline FLAN was compared with; FLAN beat zero-shot GPT-3 on 20 of 25 tasks (src: [[introducing-flan]]).

## Related
[[instruction-tuning]] — trains the model so zero-shot instructions just work
[[fine-tuning]] — the train-per-task alternative
[[prompt-caching]] — a cost trick for long prompts (different idea, same "prompt" word)

## Sources
- [[introducing-flan]]
