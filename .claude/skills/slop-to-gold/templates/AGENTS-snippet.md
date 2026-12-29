## Keeping slop out (add this block to the project's CLAUDE.md or AGENTS.md)

- Architecture and boundaries: see `ARCHITECTURE.md`. Lint rules enforce them, so fix the root cause a lint error names; don't suppress it.
- Before saying "done", run `<lint>`, `<typecheck>`, `<test>` and paste the output. For UI changes, attach a screenshot.
- Don't write comments that justify a shortcut. If the right fix is hard, stop and ask.
- When I correct you, use the `slop-to-gold` skill (Mode A): turn the correction into a check and log it in `GUARDRAILS.md`.
