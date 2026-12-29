---
name: slop-to-gold
description: Keep AI slop out of a codebase using Lauren Tan's talk "All Code Is Slop (Except Mine)" — the trust (inverse) pyramid, codebase-as-garden, lint rules instead of comments, and verification with proof. Use when STARTING A NEW PROJECT or repo (set up the foundation, guardrails and GUARDRAILS.md log), when the user corrects the agent ("don't do X", "again?", "this is slop"), when asked to reduce slop / harden / audit a repo, before merging agent-written changes, or for a periodic guardrail review.
---

# Slop to gold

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

**Examples per layer:**

| Layer | General example | Running example: "show a country's capital" (`getCapital`) |
|---|---|---|
| **1. Foundation** | A risky API (React `useEffect`) is wrapped in one safe helper; product code can't touch the raw one. Client and server live in separate folders. | `getCapital(code: CountryCode)` takes an ISO code type (`"IN" \| "US" \| …`), not free text, so `"india"`, `"Bharat"` and typos can't even be passed in. All capitals live in one data file `countries.json`; nobody types a capital inline. |
| **2. Guardrails** | Lint blocks `src/client` from importing `src/server`, with the message "call the API instead". Type checker rejects `any`. | The type checker rejects `getCapital("India")`. A lint rule blocks importing `countries.json` from anywhere except the `countries/` module, with the message "use getCapital(), don't read the raw data". |
| **3. Verification** | Unit/e2e tests pass, plus a Playwright screenshot of the page. A bug fix comes with a test that failed before. | Test that every country in the data has a non-empty capital; spot-check `getCapital("IN") === "New Delhi"`; screenshot of the UI showing it. |
| **4. Written rules** | `AGENTS.md`: "Prefer small, focused PRs." Taste and judgment that no check can decide. | `AGENTS.md`: "Some countries have more than one capital (South Africa: Pretoria, Cape Town, Bloemfontein; Bolivia: Sucre and La Paz). Show the main one and mention the others." This is a judgment call, so prose is fine. |

Notice the pattern: in the running example, layers 1–2 make wrong input **impossible**, layer 3
**proves** the right answer, and only the genuinely fuzzy case is left to prose.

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
2. **Guardrails (layer 2).** Strict types, no `any` or blanket ignores, unused-disable
   detection, and **boundary rules that match the folder layout**. Don't pre-ban things nobody
   has got wrong yet (that's over-learning). Baseline per stack:
   - **TypeScript:** `tsc --strict` (+ `noUncheckedIndexedAccess`); ESLint 9 with `typescript-eslint`
     strict, `no-explicit-any`, `ban-ts-comment`, `reportUnusedDisableDirectives: "error"`, and
     `no-restricted-imports` per folder (e.g. `src/client/**` can't import `**/server/**`, with the
     message "call the API instead").
   - **Python:** Ruff with `E,F,I,B,UP,TID,PGH,T20` (TID251 `banned-api` for wrapped libraries),
     `mypy --strict`, and `import-linter` forbidden contracts for layer boundaries (`app.api` ✗→ `app.db`).
3. **Verification (layer 3).** One command each: `lint`, `typecheck`, `test`; plus a smoke test
   that starts the app, and for UI a Playwright screenshot script. Wire all of them into CI or a
   pre-commit hook. **Show each check failing on a bad example, then passing.**
4. **Written rules (layer 4).** Add this short block to the project's `CLAUDE.md` or `AGENTS.md`
   (it points at the checks instead of repeating rules):
   ```
   ## Keeping slop out
   - Boundaries: see ARCHITECTURE.md. Lint enforces them; fix the root cause, don't suppress.
   - Before "done": run lint, typecheck, test and paste the output. UI changes: attach a screenshot.
   - No comments that justify a shortcut. If the right fix is hard, stop and ask.
   - When corrected, use the slop-to-gold skill (Mode A) and log it in GUARDRAILS.md.
   ```
5. **Memory.** Create `GUARDRAILS.md` in the project root. This log is how the project gets
   better over time (see Mode D):
   ```
   # Guardrails log
   Layers: 1 Foundation · 2 Guardrail · 3 Verification · 4 Written rule
   | Date | Mistake (pattern) | Layer | Guardrail (file / rule id) | Old copies | Proof fail→pass | Times seen |
   |---|---|---|---|---|---|---|
   ```
6. **Report** what was added per layer, with the fail→pass proof, then commit.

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
4. **Cross-project lessons:** if a guardrail would help *every* project on that stack, tell the
   user so it can be added to this skill's Mode 0 baseline and the next new project starts with it.

## Rules for yourself while coding
- **Never write a comment to justify a shortcut.** If the right fix is hard, stop and say so.
- **Scope bans** to where the problem happens (folder, file type, API). Don't over-learn one correction.
- **No untested guardrails.** You must have seen it fail.
- **Don't automate a sloppy loop** (idea 5).
