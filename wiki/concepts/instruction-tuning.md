---
type: concept
tags: [llm, machine-learning, fine-tuning]
sources: [introducing-flan]
created: 2026-12-09
updated: 2026-12-09
---

# Instruction tuning

**In one line:** fine-tuning a pretrained language model on many different tasks, each written as
a plain-English instruction, so it learns to follow *any* instruction — including tasks it never saw.

## How it works
A *pretrained* model has read huge amounts of text but was only trained to predict the next word
(note: general knowledge, not from a source). Instruction tuning adds a short extra training phase
on top (src: [[introducing-flan]]):

```
 existing datasets ──► templates ──► "Classify this movie review as positive or negative: …"
 (sentiment, NLI,                    "Translate this sentence to Danish: …"
  translation, QA…)                  "Answer the question: …"
                                              │
 pretrained model ──── small number of updates on the mixed instructions ───► instruction-tuned model
                                                                              (e.g. FLAN)
```

- **Many tasks, one model:** unlike normal [[fine-tuning]], the goal isn't one task but making the model "more amenable to solving NLP tasks in general" (src: [[introducing-flan]]).
- **Templates, not hand-writing:** writing an instruction dataset from scratch is expensive, so existing labelled datasets are rewritten into instruction form with templates (src: [[introducing-flan]]).
- **Cheap:** it takes only a small number of updates compared with pretraining — "the dessert to the main course" (src: [[introducing-flan]]).

### How to test it fairly
Training on one question-answering dataset can help on another, which would inflate results. So
datasets are grouped into **task clusters** and a whole cluster is held out from training; the model
is then tested on tasks of a truly unseen type (src: [[introducing-flan]]).

## Why it matters / when to use it
- It replaces fiddly [[zero-shot-prompting|prompt engineering]] with natural instructions people can just write (src: [[introducing-flan]]).
- One instruction-tuned model handles many tasks, instead of one fine-tuned copy per task (src: [[introducing-flan]]).
- It is the idea behind today's "chat" / "instruct" models that agents are built on (note: general knowledge, not from a source).

## Trade-offs
| Pro | Con |
|---|---|
| Generalises to unseen tasks: FLAN beat zero-shot prompting on 21/25 tasks and zero-shot GPT-3 on 20/25 (src: [[introducing-flan]]) | **Hurts small models** — only large models benefit (src: [[introducing-flan]]) |
| Cheap next to pretraining (src: [[introducing-flan]]) | Needs a large, varied mix of tasks and templates (src: [[introducing-flan]]) |
| Natural-language interface; less prompt engineering (src: [[introducing-flan]]) | Still beaten by few-shot GPT-3 on some tasks — FLAN only beat it on "some" (src: [[introducing-flan]]) |

Why small models get worse: possibly they don't have enough parameters to learn a large number of
tasks at once (src: [[introducing-flan]]).

## Real-world examples
- **FLAN** (Google Research, 2021) — the model this technique was named in; first to apply instruction tuning at scale (src: [[introducing-flan]]).
- Later instruction-tuned models such as Flan-T5, InstructGPT and most "-instruct" chat models (note: general knowledge, not from a source).

## Related
[[fine-tuning]] — instruction tuning is a special, multi-task kind of fine-tuning
[[zero-shot-prompting]] — what it improves on; an instruction-tuned model is then used zero-shot
[[agent-harness]] — agents rely on instruction-following models underneath

## Sources
- [[introducing-flan]]
