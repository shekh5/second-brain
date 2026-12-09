---
type: source
tags: [llm, machine-learning, fine-tuning]
sources: [introducing-flan]
created: 2026-12-09
updated: 2026-12-09
---

# Introducing FLAN: More generalizable Language Models with Instruction Fine-Tuning

- **Raw file:** `raw/articles/2026-12-09-introducing-flan.md`
- **Author / origin:** Maarten Bosma and Jason Wei, Google Research blog, 6 October 2021. Summary of the paper "Fine-tuned Language Models Are Zero-Shot Learners".
- **Ingested:** 2026-12-09

## Summary
A pretrained language model knows a lot, but it is unclear how best to point that knowledge at a
real task. Normal fine-tuning needs many labelled examples and a separate copy of the weights per
task; zero/few-shot prompting needs fiddly prompt engineering and fails on some tasks. Google's
FLAN takes a middle road called **instruction tuning**: fine-tune the model once on many different
tasks, each written as a plain-English instruction ("Translate this sentence to Danish"). The
instructions were made cheaply by putting existing datasets through templates. Tested on whole
task *types* it had never seen, FLAN beat zero-shot prompting on 21 of 25 tasks and zero-shot
GPT-3 on 20 of 25 — but only for large models; small models got worse.

## Key takeaways
- **Instruction tuning** = fine-tune on a large mix of tasks phrased as instructions, so the model gets good at *following instructions in general*, not at one task.
- **Cheap compared with pretraining:** only a small number of updates — "the dessert to the main course of pretraining".
- **Data from templates:** existing NLP datasets are rewritten into instruction form instead of writing a new dataset by hand.
- **Honest evaluation:** datasets are grouped into task clusters (e.g. all question answering); a whole cluster is held out from training, so the test task is truly unseen.
- **Scale matters:** at small sizes instruction tuning *hurts*; only large models generalise to unseen tasks (possible reason: too few parameters to hold many tasks).
- FLAN wasn't the first to train on instructions, but the first to do it at scale; the template code was released.

## Concepts touched
[[instruction-tuning]], [[fine-tuning]], [[zero-shot-prompting]]

## Open questions
- The post doesn't name the model size or which pretrained model FLAN starts from (the paper says a 137B-parameter LaMDA-PT model — note: general knowledge, not from this source).
- The task-cluster figure and the four tasks where FLAN did *not* help weren't captured in the text.
- 2021 result: later work (e.g. Flan-T5, RLHF-tuned chat models) built on this; worth adding a newer source to see what changed.
