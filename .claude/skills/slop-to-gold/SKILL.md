---
name: slop-to-gold
description: Keep AI slop out of a codebase using Lauren Tan's talk "All Code Is Slop (Except Mine)" — the trust (inverse) pyramid, codebase-as-garden, lint rules instead of comments, and verification with proof. Use when STARTING A NEW PROJECT or repo (set up the foundation, guardrails and GUARDRAILS.md log), when the user corrects the agent ("don't do X", "again?", "this is slop"), when asked to reduce slop / harden / audit a repo, before merging agent-written changes, or for a periodic guardrail review.
---

# Slop to gold

Source: Lauren Tan, *All Code Is Slop (Except Mine)*, AI Engineer, https://www.youtube.com/watch?v=O_zcc6Xl12g
(wiki: `wiki/sources/turning-slop-into-gold.md`, `wiki/concepts/deterministic-guardrail.md`).

> Don't just tell the AI to write better code. Build a workspace where the AI can't easily make
> mistakes, and make every mistake it does make impossible to repeat.

## The five ideas (in order)

### 1. The trust pyramid (Lauren calls it an "inverse pyramid", 2:03)
Spend the most effort where checks are **deterministic**, and the least on prose.

```
        ┌──────────────┐   4. WRITTEN RULES  AGENTS.md, CLAUDE.md, skills: judgment only   ← least effort
      ┌─┴──────────────┴─┐ 3. VERIFICATION   run it, screenshots/video, tests, proofs
    ┌─┴──────────────────┴─┐ 2. GUARDRAILS   lint rules, types, compiler, boundary checks
  ┌─┴──────────────────────┴─┐ 1. FOUNDATION  architecture + simple APIs: mistakes can't be written ← most effort
  └──────────────────────────┘
```
Fix every problem at the **lowest layer number that can express it** (1 beats 2 beats 3 beats 4).

### 2. The codebase is a garden
Agents copy whatever looks like the established pattern. One hack left in the repo gets copied
everywhere ("weeds"). When you ban a pattern, **remove the existing copies too**.

### 3. Comments vs lint rules
A comment is a sticky note; a lint rule is a locked door with a sign to the right door.
- Agents use comments and markdown to **justify shortcuts**, and comments go stale. Lauren's team bans ~99% of comments.
- Every lint message must say **what to do instead**: `no client→server imports: call src/client/api.ts instead`.

### 4. Verification: spend tokens on checking
Lauren says most of her tokens go to verification; a peer she quotes says ~70%. Review **evidence**,
not just diffs: test output, screenshots or video, state charts, and proofs for critical logic.

### 5. Foundations before factories
"If your inner loop produces slop, automating it just produces more slop." Don't add bots,
pipelines or auto-merge until layers 1–3 are solid.

---

## Mode 0 — New project: build the foundation
Run when a project is new or nearly empty (also "set up this repo", "start a project").

1. **Foundation (layer 1).** Agree a folder layout with explicit boundaries, e.g. `src/client` vs
   `src/server`, or `app/api` → `app/services` → `app/db`. Write it as a 5-line tree in `ARCHITECTURE.md`.
   Prefer simple, hard-to-misuse internal APIs over flexible ones.
2. **Guardrails (layer 2).** Add the tested baseline for the stack from
   `references/stack-baselines.md`: strict types, no `any`/blanket ignores, unused-disable
   detection, and **boundary rules that match the folder layout**. Don't pre-ban things nobody
   has got wrong yet (that's over-learning).
3. **Verification (layer 3).** One command each: `lint`, `typecheck`, `test`; plus a smoke test
   that starts the app, and for UI a Playwright screenshot script. Wire all of them into CI or a
   pre-commit hook. **Show each check failing on a bad example, then passing.**
4. **Written rules (layer 4).** Add the short block from `templates/AGENTS-snippet.md` to the
   project's `CLAUDE.md` or `AGENTS.md`. It points at the checks instead of repeating rules.
5. **Memory.** Copy `templates/GUARDRAILS.md` to the project root. This log is how the project
   gets better over time (see Mode D).
6. **Make it travel.** Copy this skill folder into the project's `.claude/skills/slop-to-gold/`
   so every future session in that repo has it.
7. **Report** what was added per layer, with the fail→pass proof, then commit.

## Mode A — The user corrected you (every time)
1. **Fix the instance** at the root cause, not with a patch around it.
2. **Name the pattern** in one line ("agents use setTimeout to wait for render").
3. **Check `GUARDRAILS.md`:** if this mistake is already logged, the old guardrail **failed**. Strengthen it (move it to a lower layer number) instead of adding a duplicate.
4. **Build the guardrail** at the lowest layer number possible (Foundation → Guardrail → Verification → Written rule). The message says what to do instead. **See it fail on the bad code and pass on the fix.**
5. **Weed the garden:** `rg` the repo for other copies. Fix the small, safe ones; list the rest with file:line and keep the rule at warn until they're fixed.
6. **Wire it in** (lint script, pre-commit, CI). A check nobody runs is just prose.
7. **Log it** as one row in `GUARDRAILS.md`.
8. **Report:** `Mistake | Layer | Guardrail | Old copies fixed/listed | Proof`, ending with
   **"Next agent can't repeat this because: …"**

If only layer 4 (prose) is possible, say why in one sentence.

## Mode B — Slop audit of an existing repo
1. Scan and count (with the worst file:line examples):
   - excuse comments: `HACK`, `workaround`, `quick fix`, `temporary`, `for now`
   - suppressions: `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `# type: ignore`, `# noqa`, `any`
   - timing hacks: `setTimeout`/`sleep`/`requestAnimationFrame` used to "wait for" something
   - duplicated or deprecated code that still looks normal
   - prose rules in `AGENTS.md`/`CLAUDE.md`/comments that **could be a check**
   - missing basics: no strict types, no lint in CI, no boundary rules, no smoke test
2. Prioritise by copies × damage. For each top item give the layer, the exact check and the clean-up size.
3. Add small, safe guardrails now; ask before big refactors. Start `GUARDRAILS.md` if missing.

## Mode C — Before merging agent-written work
Done means **evidence**: passing lint/type/test output pasted, a screenshot or recording for UI
changes, and for a bug fix a test that failed before and passes after. No evidence means not done.

## Mode D — Guardrail review: how the project improves itself
Run when asked, weekly, or whenever `GUARDRAILS.md` gets 5+ new rows.
1. **Promote prose:** every row still at layer 4, try again to move it to 1–3.
2. **Repeats:** any mistake logged twice means its guardrail is too weak. Strengthen it.
3. **Prune:** delete prose lines in `AGENTS.md`/`CLAUDE.md` that a check now enforces; point to the check.
4. **Cross-project lessons:** if a guardrail would help *every* project on that stack, propose
   adding it to `references/stack-baselines.md` in the master copy of this skill
   (`shekh5/second-brain`, `.claude/skills/slop-to-gold/`) so the next new project starts with it.

## Rules for yourself while coding
- **Never write a comment to justify a shortcut.** If the right fix is hard, stop and say so.
- **Scope bans** to where the problem happens (folder, file type, API). Don't over-learn one correction.
- **No untested guardrails.** You must have seen it fail.
- **Don't automate a sloppy loop** (idea 5).
