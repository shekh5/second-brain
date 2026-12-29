---
name: slop-to-gold
description: Reduce AI slop in a codebase the way Lauren Tan's talk "All Code Is Slop (Except Mine)" teaches — turn every correction of the coding agent into a deterministic guardrail (design change, lint rule, type, test) instead of a prose rule, clean up existing copies of the bad pattern, and prove changes work with evidence. Use when the user corrects the agent ("don't do X", "this is slop", "again you did…"), asks to reduce slop, harden a repo for agents, audit agent-written code, or before merging agent-written changes.
---

# Slop to gold

Agents copy whatever looks like the established pattern in a codebase, good or bad. Rules
written in prose (`AGENTS.md`, `CLAUDE.md`, comments) can be ignored or used as excuses;
checks in code can't. So **fix the environment, not just the output.**
Background: `wiki/sources/turning-slop-into-gold.md`, `wiki/concepts/deterministic-guardrail.md`.

## The trust ladder: where a fix should live
Pick the **highest rung that works**. Go lower only when the rung above can't express it.

| Rung | Fix lives in | Example |
|---|---|---|
| 1. Design it away | API, types, architecture, folder boundaries | Wrap a nuance-heavy API (React `useEffect`) in a safe helper; ban the raw one |
| 2. Static check | Lint rule, type check, compiler flag, dependency-boundary check | ESLint `no-restricted-syntax` / `no-restricted-imports`; Ruff `TID251` banned-api; `import-linter`; `dependency-cruiser`; `tsc --strict` |
| 3. Test / verification | Unit, property-based or end-to-end test, or a runtime check | Test that reproduces the bug; Playwright screenshot of the flow |
| 4. Prose (last resort) | One short line in `AGENTS.md` / `CLAUDE.md` | Only for real judgment calls with no checkable yes/no |

## Mode A: when the user corrects you
Run this every time the user points out a mistake, in addition to fixing it.

1. **Fix the instance**, at the root cause rather than with a patch around it.
2. **Name the pattern** in one line: "agents import server code into client files".
3. **Climb the ladder:** choose the highest rung (table above) and build it:
   - The error message must say **what to do instead and why**, e.g. `Don't use setTimeout to wait for render; update state and let React re-render (see src/ui/README)`. A bare "not allowed" invites a workaround.
   - Prove the check works: run it, see it **fail on the bad code** and **pass on the fixed code**. Paste both outputs.
4. **Weed the garden:** search the whole repo for other copies of the pattern (`rg`). Fix them if the change is safe and small; otherwise list them with file:line and leave the check in warn mode. Never leave old copies quietly in place, because the next agent will copy them.
5. **Wire it in:** make sure the check runs where it will be hit: the lint script, pre-commit hook, CI. A check nobody runs is prose.
6. **Report** the correction as a table:

   | Mistake | Rung | Guardrail added | Old copies fixed / listed | Proof |
   |---|---|---|---|---|

If no rung above 4 is possible, say why in one sentence before writing a prose rule.

## Mode B: audit a repo for slop
When asked to reduce slop, harden a repo, or review agent-written code:

1. **Scan for slop signals** (report counts plus the worst examples with file:line):
   - Excuse comments: `HACK`, `workaround`, `quick fix`, `temporary`, `for now`, comments explaining why a rule was broken
   - Suppressions: `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `# type: ignore`, `# noqa`, `any`
   - Timing hacks: `setTimeout`/`sleep`/`requestAnimationFrame` used to "wait for" something
   - Duplicated or deprecated code that still looks like a normal pattern
   - Prose rules in `AGENTS.md` / `CLAUDE.md` / comments that **could be a check**
2. **Prioritise:** most copies plus most damage first.
3. **Propose** for each top item: the rung, the exact check, and the clean-up size. Ask before large refactors. Small, safe guardrails can be added straight away.
4. **Move prose to code:** for every prose rule that became a check, shorten or delete the prose line and point to the check.

## Mode C: before merging agent-written work
Review **evidence, not just the diff.** Make sure the change comes with:
- test or lint output that passed (paste it)
- for UI, a screenshot or short recording of the feature working (Playwright is fine)
- for a bug fix, a test that failed before and passes after

No evidence means not done: produce it, or say what's blocking it.

## Rules for yourself while coding
- **Never write a comment to justify a shortcut.** If the right fix is hard, stop and tell the user instead of hiding the problem in a comment.
- **Don't over-learn a single correction** into a rule that bans legitimate uses. Scope the check to where the problem actually happens (folder, file type, API).
- **Don't add a check you haven't seen fail.** An untested guardrail is decoration.
- **Foundations before automation:** don't build bots or pipelines on top of a loop that still produces slop. Automating slop just makes more slop.

## Output
End with the report table (Mode A), the prioritised list (Mode B) or the evidence checklist
(Mode C), plus one line: **"Next agent can't repeat this because: …"**
