# Stack baselines (layer 2 guardrails for a new project)

Tested on 2026-12-29: each config below caught the bad example shown and passed on clean code.
Pin versions when installing, and change the boundary rules to match the project's real folders.
**Add to this file** (Mode D, step 4) when a guardrail proves useful in more than one project.

## TypeScript / JavaScript (ESLint 9 flat config)
Tested with eslint 9.39.1, @eslint/js 9.39.1, typescript-eslint 8.46.2, typescript 5.9.3.

```bash
npm i -D eslint@9 @eslint/js@9 typescript-eslint@8 typescript@5
```

`eslint.config.js`
```js
import js from "@eslint/js";
import tseslint from "typescript-eslint";

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.strict,
  {
    linterOptions: { reportUnusedDisableDirectives: "error" },
    rules: {
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/ban-ts-comment": ["error", { "ts-expect-error": "allow-with-description" }],
    },
  },
  // Boundary rule: match it to ARCHITECTURE.md
  {
    files: ["src/client/**"],
    rules: {
      "no-restricted-imports": ["error", {
        patterns: [{ group: ["**/server/**"], message: "Client code must not import server code. Call the API instead (src/client/api.ts)." }],
      }],
    },
  },
);
```

`tsconfig.json` (key options)
```json
{ "compilerOptions": { "strict": true, "noUncheckedIndexedAccess": true } }
```

Caught in testing: a client→server import, `any`, `@ts-ignore`.

**When a correction calls for banning a specific call** (only then, Mode A):
```js
"no-restricted-syntax": ["error", {
  selector: "CallExpression[callee.name='setTimeout']",
  message: "Don't use setTimeout to wait for render. Update state and let the framework re-render.",
}],
```
Scope it with `files: [...]` to where the problem happens.

## Python (Ruff + mypy + import-linter)
Tested with ruff 0.14.3, mypy 1.18.2, import-linter 2.5.2.

```bash
pip install ruff mypy import-linter
```

`pyproject.toml`
```toml
[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "TID", "PGH", "T20"]
# TID = banned APIs, PGH = no blanket "type: ignore", T20 = no print()

[tool.ruff.lint.flake8-tidy-imports.banned-api]
# Example: route every HTTP call through one wrapper
"requests".msg = "Use app.http.client (it sets timeouts and retries)."

[tool.mypy]
strict = true

[tool.importlinter]
root_package = "app"

[[tool.importlinter.contracts]]
name = "API must not touch the database directly; go through app.services"
type = "forbidden"
source_modules = ["app.api"]
forbidden_modules = ["app.db"]
```

Run: `ruff check . && mypy app && lint-imports`

Caught in testing: a banned `requests` import, a blanket `# type: ignore`, `print()`, unsorted
imports, and an `app.api → app.db` import.

## Verification starters (layer 3)
- **Tests:** `vitest` or `jest` (TS), `pytest` (Python). Keep one command: `npm test` / `pytest`.
- **Smoke test:** a script that starts the app and checks one endpoint or page responds.
- **UI evidence:** a Playwright script that opens the main pages and saves screenshots to `artifacts/`.
- **Property-based tests** for core logic: `fast-check` (TS), `hypothesis` (Python).
- Wire `lint`, `typecheck` and `test` into CI (GitHub Actions) and/or a pre-commit hook.
