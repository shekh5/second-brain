---
type: topic
tags: [ai-agents]
sources: [inside-the-software-factory, langchain-agent-development-lifecycle, atlan-adlc-vs-sdlc, google-automate-agent-lifecycle, lean4-formal-verification-for-engineers, self-improvement-memory-crsi, lovable-set-intelligence-free, cognition-40x-merged-prs, anatomy-of-effective-commerce-agents, ai-native-sdlc-playbook, mcpcurl-readme]
created: 2026-11-14
updated: 2026-12-09
---

# AI Agents — map

An **AI agent** is a program where a language model decides which steps to take and which tools
to call to reach a goal, rather than following fixed code (note: general knowledge, not from a source).
The models themselves — how they're trained to follow instructions — are mapped in [[large-language-models]].
This page maps how agents are built, tested, shipped and run. ⬜ = no page yet (add a source!).

## 1. Agents in software delivery
- [[software-factory]] — a repeatable delivery loop where coding agents write more of the patches
- [[ai-native-sdlc]] — six stages, a committed file per stage, hooks enforce policy, humans own the prod gate
- [[ephemeral-environment]] — throw-away VMs with every service, rebuilt often, so agents can test their own work
- [[formal-verification]] — prove agent-written code meets a human-owned spec (Lean, Verus, kernels)
- [[differential-testing]] — compare production code with a reference model on millions of random inputs
- [[deterministic-guardrail]] — turn every agent correction into a lint rule/type/boundary, not a prose rule (trust pyramid)
- [[runtime-verification]] — the agent runs the app itself and hands back videos/screenshots
- [[property-based-testing]] — state a property, let a tool generate inputs to break it

## 2. The agent development lifecycle
- [[agent-development-lifecycle]] — build → test → deploy → monitor, then iterate; governance around it
- [[adlc-vs-sdlc]] — why agents need a different lifecycle than normal code
- [[agent-harness]] — build: frameworks vs runtimes vs harnesses
- [[model-context-protocol]] — build: MCP, the standard plug for giving agents tools (servers, tools/list, JSON-RPC)
- [[agent-skill]] — build: instructions loaded on demand; one agent + skills beats many subagents for commerce
- [[agent-memory]] — build: typed per-user facts in your own DB, user can view/delete
- [[agent-evaluation]] — test: datasets, metrics, experiments, simulations
- [[agent-runtime]] — deploy: durable execution, human-in-the-loop, sandboxes, context hub
- [[long-running-agent]] — agents that work for hours/days: inboxes, forkable histories, checkpointed sandboxes
- [[copy-on-write]] — the trick that makes forking a whole agent sandbox cheap
- [[agent-observability]] — monitor: traces, signals, feedback, dashboards

## 3. Running agents safely
- [[agent-governance]] — cost, tool access + audit trails, discoverability
- [[prompt-caching]] — the main cost lever: stable prompt prefix, 90–99% cache hits
- [[prompt-injection]] — hidden instructions in text the agent reads; screen it, limit privileges
- [[grounding]] — facts come from tools/code, the model only narrates
- [[context-engineering]] — keep the agent's business context governed, versioned and fresh

## 4. Agents that improve themselves
- [[recursive-self-improvement]] — LLMs propose, test and keep edits to the harness, round after round
- [[self-improvement-memory]] — the optimizer's diary of problems, edits and outcomes; lets improvement continue after a model/benchmark change

## Suggested learning order
1. [[agent-development-lifecycle]] — the big picture first
2. [[adlc-vs-sdlc]]
3. [[agent-harness]]
4. [[model-context-protocol]]
5. [[agent-skill]]
6. [[agent-memory]]
7. [[agent-evaluation]]
8. [[grounding]]
9. [[context-engineering]]
10. [[agent-runtime]]
11. [[long-running-agent]]
12. [[agent-observability]]
13. [[agent-governance]]
14. [[prompt-caching]]
15. [[prompt-injection]]
16. [[software-factory]] — the same loop applied to producing software with agents
17. [[ai-native-sdlc]]
18. [[ephemeral-environment]]
19. [[formal-verification]] — how to trust what the factory produces
20. [[differential-testing]]
21. [[deterministic-guardrail]] — build these foundations before a factory
22. [[runtime-verification]]
23. [[property-based-testing]]
24. [[recursive-self-improvement]] — after harness + evaluation make sense
25. [[self-improvement-memory]]
