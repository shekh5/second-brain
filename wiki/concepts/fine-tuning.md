---
type: concept
tags: [llm, machine-learning, fine-tuning]
sources: [introducing-flan]
created: 2026-12-09
updated: 2026-12-09
---

# Fine-tuning

**In one line:** taking a model that was already trained on general data (pretrained) and training
it a bit more on a labelled dataset so it gets good at a specific job.

## How it works
```
 huge unlabelled text ──pretraining (expensive)──► pretrained model (BERT, T5, …)
                                                        │
                       labelled examples for task X ───► fine-tuning (cheaper) ──► model for task X
```
Classic fine-tuning trains a pretrained model such as BERT or T5 on a labelled dataset to adapt it
to one *downstream task* (the real job you care about, e.g. sentiment classification)
(src: [[introducing-flan]]).

## Why it matters / when to use it
Use it when you have plenty of labelled examples for one task and want the best accuracy on it
(note: general knowledge, not from a source). A multi-task variant, [[instruction-tuning]], fine-tunes
on many instruction-phrased tasks at once to make the model good at tasks in general
(src: [[introducing-flan]]).

## Trade-offs
| Pro | Con |
|---|---|
| Strong results on the target task (note: general knowledge, not from a source) | Needs a large number of labelled training examples (src: [[introducing-flan]]) |
| Far cheaper than pretraining from scratch (note: general knowledge, not from a source) | One stored copy of the weights per task — impractical for large models (src: [[introducing-flan]]) |
| | The model is specialised; it doesn't get better at unrelated tasks (note: general knowledge, not from a source) |

## Real-world examples
- Fine-tuning BERT or T5 for a downstream NLP task (src: [[introducing-flan]]).
- FLAN: a pretrained model fine-tuned on many instruction tasks ([[instruction-tuning]]) (src: [[introducing-flan]]).

## Related
[[instruction-tuning]] — fine-tune on many tasks at once, as instructions
[[zero-shot-prompting]] — the no-training alternative: just describe the task in the prompt

## Sources
- [[introducing-flan]]
