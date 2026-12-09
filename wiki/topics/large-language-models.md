---
type: topic
tags: [llm, machine-learning]
sources: [introducing-flan]
created: 2026-12-09
updated: 2026-12-09
---

# Large Language Models — map

A **large language model (LLM)** is a neural network trained on huge amounts of text to predict the
next word; the same model can then translate, answer questions, write code and power agents
(note: general knowledge, not from a source). This page maps how LLMs are trained and adapted.
For how agents are built *on top* of LLMs, see [[ai-agents]]. ⬜ = no page yet (add a source!).

## 1. Training and adapting a model
- ⬜ pretraining — the expensive first phase: learn from a huge pile of unlabelled text
- [[fine-tuning]] — extra training on labelled data for one task; one model copy per task
- [[instruction-tuning]] — fine-tune on many tasks written as instructions; generalises to unseen tasks (FLAN)
- ⬜ RLHF — tuning with human preference feedback (the next step after instruction tuning)

## 2. Using a model without training it
- [[zero-shot-prompting]] — describe the task (zero-shot) or add a few examples (few-shot)
- [[prompt-caching]] — reuse the processed prompt prefix to cut cost

## Suggested learning order
1. [[fine-tuning]]
2. [[zero-shot-prompting]]
3. [[instruction-tuning]] — why modern models just follow instructions
4. then move on to [[ai-agents]]
