---
type: source
tags: [ai-agents, software-engineering, coding-agents, testing, formal-verification]
sources: []
created: 2026-12-28
updated: 2026-12-29
---

# All Code Is Slop (Except Mine) — Lauren Tan

- **Raw file:** `raw/notes/2026-12-28-turning-slop-into-gold.md`
- **Author / origin:** Lauren Tan (nicknamed "Potato"), AI Engineer conference talk, ~17 min. Video: https://www.youtube.com/watch?v=O_zcc6Xl12g (YouTube title: "All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI", channel "AI Engineer"). Transcript pasted by the owner; the URL was added on 2026-12-29. The video's first chapter is titled "Turning slop into gold".
- **Ingested:** 2026-12-28

> **Transcript fixes:** this is an auto-transcript. "ploy requests" = pull requests, "lit rules" =
> lint rules, "agents.mmd" = `AGENTS.md`, "TA plus" = TLA+, "lean" = Lean, "use effect" = React's
> `useEffect`, "jen/jank" = UI stutter. The product she works on is spelled several ways in the
> auto-transcript ("Graphbot", "Grokbot"…), so its exact name isn't stated here as fact.

## Summary
With agents, anyone can be a "coding machine": the speaker shipped 3,000 PRs in one month. The real
job becomes **keeping or improving code quality while output explodes**, and the answer is
**trust**: invest in the agent's environment so you can trust what agents do. Her "inverse trust
pyramid" puts most effort into **deterministic** layers (the codebase itself, then lint rules,
types, compilers and tests), then **verification** (runtime and formal), and only a little into
**prose** (rules, skills, `AGENTS.md`). The core habit: every time you correct an agent, turn the
correction into a deterministic check or design the problem away. Her team now ships ~11,000 PRs a
month with a ~0.5% revert rate, and the app has got *faster*. Build these foundations **before**
automating with a software factory, or the factory just produces more slop.

## Key takeaways
- **Correct the codebase, not the prompt.** A lint rule is reproducible and trustworthy; a line in `AGENTS.md` is not.
- **The codebase is the agent's biggest input**, and agents copy whatever looks like the established pattern, bad patterns included. Keep it pristine.
- **Ban what needs nuance.** `useEffect` is banned in product code; imports between `electron/main` and `electron/renderer` are blocked by lint and a dependency-graph analyzer.
- **Ban (almost all) comments.** Agents use comments and markdown to justify shortcuts; comments go stale and can't be enforced. Lint errors that explain the root-cause fix replace them.
- **Review shrinks to verification artifacts:** videos, screenshots, diagrams, proofs.
- **Agents make old, expensive techniques cheap:** formal methods, property-based testing and fuzzing are now affordable. Most tokens go to verification.
- **Foundations first, factory second.** Automating a sloppy inner loop just multiplies slop and token cost.

## Notes by chapter (synced to video time)

**0:00 — Turning slop into gold**
- Shipped 3,000 PRs to production last month. Before agents, only outliers ("coding machines") produced at that volume.
- Thesis: the engineer's job is to maintain or improve quality while massively increasing productivity.
- Some call it a [[software-factory]]; she calls it **trust**. Not blind trust: invest in the environment. It took her 6 months.

**2:03 — The trust pyramid and codebase quality**
- Inverse pyramid of where to spend effort (see [[deterministic-guardrail]]):
  1. **Code itself:** API design, architecture, refactoring (deterministic).
  2. **Static checks:** lint rules, type systems, compilers, tests (deterministic).
  3. **Verification:** runtime and formal; also checks the agent understood your intent.
  4. **Prose:** rules, skills, `AGENTS.md`, for things that need judgment (smallest layer).
- 3:01: "Agents generate their outputs based on their inputs." When correcting an agent, make it a deterministic check instead of another line in the rules.
- 3:27: the codebase is a **garden**. In 2024 she reviewed ~3 PRs a day from colleagues; now it's ~300. Workarounds, anti-patterns and deprecated code get copied like weeds spreading.

**5:00 — Dune and enforceable architecture**
- Dune: their own client framework ("like Next.js for Electron apps"), full of constraints and lint rules encoding lessons learned.
- "Anything that requires nuance to use well often leads to slop." `useEffect` is banned in product code and only allowed inside Dune's own APIs, so the problem is "categorically eliminated".
- 6:10: **context through directory structure.** Top-level `electron/renderer` and `electron/main` folders, and imports between them are banned. This came from a lesson at Cursor, where agents imported main-thread code into the renderer and caused jank.

**6:56 — Replacing comments with lint rules**
- Agents use markdown (docs, comments, rules, skills) to justify *not* doing the right thing, or over-learn one small correction into a permanent rule.
- Cursor example: agents loved `setTimeout`, `requestAnimationFrame` and `requestIdleCallback` as quick fixes for an architecture clash (VS Code imperative vs React declarative). Timer churn → garbage collection → lag. The comments defending each hack spread the pattern.
- 8:20: they now **ban ~99% of comments**: they go stale, humans don't read them, they give agents an escape hatch, and they aren't enforceable.
- Instead: lint rules with helpful error messages telling the agent to fix the root cause.
- Principle (9:10): every correction becomes a deterministic check or a design change. Eventually "there's nothing left to review" and agents merge most of their own PRs.

**9:40 — Runtime verification and feature maps**
- Code review has shrunk to looking at verification artifacts: videos, screenshots, diagrams, formal proofs.
- [[runtime-verification]]: let the agent run the app itself with real debugging tools (Chrome DevTools Protocol).
- **Feature map:** a site map of every feature from the user's view, so "the thingy in the left sidebar" has a shared name.
- Custom CLIs inside skills, so agents reuse the same driver: fewer tokens, and testable.

**10:50 — Formal verification and UI testing**
- [[formal-verification]]: TLA+ model-checks major user flows (notifications across devices and platforms). Lean proves algorithms in their custom virtualization library (no flicker or jitter).
- Found "quite a few bugs", but "not a silver bullet": just one more layer.
- [[property-based-testing]] for UIs with a library called Bombadil, which has already caught UI bugs.

**11:51 — Spending tokens on verification**
- Quotes a tweet from "Cindy": six months ago she couldn't trust agents because subtle bugs got merged. Now ~70% of her daily tokens go to verification. The speaker says most of hers do too.
- None of these techniques are new. They used to be too expensive to write and maintain, and agents cut that cost: "a golden age of software testing and verification".
- Her `statechart` skill (in her plugin, transcribed as "potato stack") draws state machines from the user's point of view, which are easier to review alongside videos and screenshots.

**13:32 — 11,000 PRs and a 0.5% revert rate**
- Team shipped ~11,000 PRs to production last month, with a new stable client release about once a day.
- 227 people contributed at least one PR in October, many of them drive-by contributors with little context.
- Revert rate fell relative to volume and is steady at ~0.5%.
- App performance (startup, typing, opening and switching chats) *improved* despite the velocity, even as an Electron app.

**15:11 — Foundations before software factories**
- When you correct an agent, improve the codebase first: add a lint rule to stop new cases, then clean up the old ones, then strengthen verification.
- "If your inner coding loop produces slop, then automating that loop just produces more slop", plus ever more tokens.
- With foundations in place, build the outer loop (connectors, routines, cloud agents). Example: every release automatically starts a project that fuzzes the whole app like a real user, opens fix PRs for each bug found, and auto-merges them.
- "Most product code that we land no longer really requires deep human review."

## Concepts touched
[[deterministic-guardrail]], [[runtime-verification]], [[property-based-testing]],
[[formal-verification]], [[software-factory]], [[ai-native-sdlc]], [[agent-skill]], [[agent-evaluation]]

## Open questions
- All numbers (3,000 and 11,000 PRs a month, 0.5% reverts, 227 contributors) are the speaker's own and can't be checked. PR count measures volume, not value (same caveat as [[cognition-40x-merged-prs]]).
- The "70% of tokens on verification" figure is second-hand, from a tweet.
- Banning ~99% of comments is a strong position. Which 1% survive, and how is it enforced?
- Find the talk's slides and the Bombadil library to add as sources.
