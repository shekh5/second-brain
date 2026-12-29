---
type: concept
tags: [ai-agents, software-engineering, coding-agents, code-quality]
sources: [turning-slop-into-gold, ai-native-sdlc-playbook]
created: 2026-12-28
updated: 2026-12-28
---

# Deterministic guardrail

**In one line:** a rule that code *enforces* (a lint rule, a type, a compiler error, an
architecture boundary, a hook), rather than one written in prose that an agent may or may not
follow.

## How it works
Every time you correct a coding agent, choose where the fix lives. The "inverse trust pyramid"
says to put most effort at the top, which is deterministic (src: [[turning-slop-into-gold]]):

```
 ┌──────────────────────────────────────────────┐
 │ 1. CODE ITSELF  API design, architecture      │  deterministic ◄ most effort
 ├──────────────────────────────────────────────┤
 │ 2. STATIC CHECKS  lint, types, compiler, tests│  deterministic
 ├──────────────────────────────────────────────┤
 │ 3. VERIFICATION  runtime + formal             │  checks behaviour & intent
 ├──────────────────────────────────────────────┤
 │ 4. PROSE  rules, skills, AGENTS.md            │  judgment ◄ least effort
 └──────────────────────────────────────────────┘
```

The loop (src: [[turning-slop-into-gold]]):
1. The agent makes a mistake.
2. Don't add a line to `AGENTS.md`. Add a lint rule, a type, or redesign the API so the mistake **can't be written**.
3. Give the error message a clear root-cause fix, so the agent repairs the real problem instead of patching around it.
4. Clean up existing occurrences, because agents copy whatever looks like the established pattern.

Over time there is less and less to catch in review, until agents can merge most of their own PRs (src: [[turning-slop-into-gold]]).

## Why it matters / when to use it
- **The codebase is the agent's biggest input.** Agents copy workarounds, anti-patterns and deprecated code because they look normal: weeds spreading in a garden (src: [[turning-slop-into-gold]]).
- **Prose isn't enforceable.** Agents use comments and docs to *justify* shortcuts, or over-learn one small correction into a permanent rule (src: [[turning-slop-into-gold]]).
- **Reproducible = trustworthy:** a check behaves the same every run, while a model may ignore a written rule (src: [[turning-slop-into-gold]]). The AI-native SDLC playbook makes the same split: hooks enforce policy, while skills only advise (src: [[ai-native-sdlc-playbook]]).

Use it when a correction is a clear yes/no ("never import X here"). Keep prose for things that
truly need judgment (src: [[turning-slop-into-gold]]).

## Trade-offs
| Pro | Con |
|---|---|
| Whole classes of bugs "categorically eliminated", so they never reach review again (src: [[turning-slop-into-gold]]) | Takes up-front effort: about 6 months for the speaker to reach high trust (src: [[turning-slop-into-gold]]) |
| Same result every run, unlike prompt rules (src: [[turning-slop-into-gold]]) | Banning powerful tools (e.g. `useEffect`) means building safer wrappers yourself (src: [[turning-slop-into-gold]]) |
| Helpful error messages teach the agent the right fix (src: [[turning-slop-into-gold]]) | Too many rules can block legitimate edge cases; you need an escape route for experts (note: general knowledge, not from a source) |
| Review shrinks, so agents can auto-merge (src: [[turning-slop-into-gold]]) | Only catches what's statically checkable; behaviour still needs verification (src: [[turning-slop-into-gold]]) |

## Real-world examples
- **Ban what needs nuance:** React's `useEffect` is banned in product code and allowed only inside the in-house framework (Dune) (src: [[turning-slop-into-gold]]).
- **Context through directory structure:** `electron/main` and `electron/renderer` folders, with imports between them blocked by lint and a dependency-graph analyzer. This prevents main-thread code causing UI jank (src: [[turning-slop-into-gold]]).
- **No comments:** ~99% of code comments banned because they go stale and give agents an escape hatch; lint messages replace them (src: [[turning-slop-into-gold]]).
- **Hooks as gates:** must-follow policy goes in hooks and admin-managed settings (src: [[ai-native-sdlc-playbook]]).
- This repo has a `slop-to-gold` skill (`.claude/skills/slop-to-gold/SKILL.md`) that runs this loop on coding projects (note: general knowledge, not from a source).
- In this wiki, `scripts/lint.py` checks links and the index mechanically instead of trusting Claude to remember (note: general knowledge, not from a source).

## Related
[[ai-native-sdlc]] — hooks (deterministic) vs skills (advisory) is the same idea
[[agent-skill]] — the prose layer: useful for judgment, weak for hard rules
[[runtime-verification]] — layer 3: check behaviour, not just code shape
[[formal-verification]] — layer 3 at its strongest: prove properties
[[grounding]] — same spirit: trust deterministic code, let the model do the fuzzy part
[[software-factory]] — guardrails are the foundation a factory needs first

## Sources
- [[turning-slop-into-gold]]
- [[ai-native-sdlc-playbook]]
