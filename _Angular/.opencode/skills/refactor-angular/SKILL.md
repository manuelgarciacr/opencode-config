---
name: refactor-angular
description: Use when refactoring Angular/TypeScript code in the workspace. Reviews comments/JSDoc affected by the refactor, updates tests, and splits long code blocks.
---

# Refactor Angular

## Workflow

1. **Understand before changing**
   - Read the target file and its usages (grep/references).
   - Identify the public API surface (`public-api.ts`, barrels) and related specs.
   - Follow project `AGENTS.md` for style, naming, and license rules.

2. **Refactor**
   - Make the smallest coherent change; do not alter the public API unless explicitly requested.
   - Keep one responsibility per function/method.
   - Propose diffs, not full files.

3. **Comments and JSDoc (required for touched files)**
   - Review comments/JSDoc that mention identifiers, parameters, defaults, errors, or refactored behavior.
   - Fix semantic mismatches and lexical/typo issues.
   - Update `@param`/`@returns` to match the current signature (including `null`/`undefined`, validation, thrown errors, and defaults).
   - Remove obsolete or redundant comments; do not add comments that restate the obvious.

4. **Split long blocks**
   - Extract mixed-responsibility blocks into clearly named functions or private methods.
   - Separate multi-phase logic; avoid deep nesting when extraction helps.
   - Do not introduce hidden side effects.

5. **Tests**
   - Update specs affected by renamed symbols or behavior changes.
   - Add regression cases as needed: happy path, defaults, `null`/`undefined`, errors, and no-mutation.
   - Keep the existing test style and helpers.

6. **Verify**
   - Run affected specs only (use the project build/test skill for commands).
   - Run `tsc --noEmit` when useful.

## Checklist
- [ ] No comment/JSDoc refers to old names or behavior.
- [ ] Signature and JSDoc match.
- [ ] Long mixed-responsibility blocks are split.
- [ ] Tests cover refactored behavior and regressions.
