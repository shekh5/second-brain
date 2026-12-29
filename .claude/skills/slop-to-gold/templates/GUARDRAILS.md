# Guardrails log

Every time the agent is corrected, add one row. This log is how the project stops repeating
mistakes (method: `slop-to-gold` skill, from Lauren Tan's "All Code Is Slop (Except Mine)").

Layers: **1** Foundation (design makes the mistake impossible) · **2** Guardrail (lint/type/boundary)
· **3** Verification (test/smoke/screenshot) · **4** Written rule (judgment only; try to promote it later).

| Date | Mistake (pattern) | Layer | Guardrail (file / rule id) | Old copies | Proof it fails→passes | Times seen |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | client imported server code | 2 | `eslint.config.js` → `no-restricted-imports` | 3 fixed | `npm run lint` output in PR #… | 1 |

## Review notes
- YYYY-MM-DD: promoted N written rules to checks; strengthened M repeats.
