---
name: refactor-project
description: Use when refactoring code in the oauth2 project. Provides project-specific refactoring guidance for the ngx-oauth2-oidc library.
---

# Refactor Project (oauth2)

## Workflow

1. **Check public API impact**
   - Identify changes affecting `public-api.ts` and barrel exports.
   - Keep `type` re-exports explicit.
   - Do not silently rename public API symbols (the existing `sufix` spelling is intentional).

2. **Refactor**
   - Preserve OAuth2/OIDC wire-format compatibility (snake_case keys).
   - Keep the library tree-shakable (static named exports, no side effects).
   - Propose diffs, not full files.

3. **Update dependent code**
   - Update schematics if the public API or setup flow changes.
   - Keep `ng-add` working for both standalone (`app.config.ts`) and NgModule (`app.module.ts`) targets.

4. **Verify**
   - Use the `oauth2-build` skill for build, affected-spec, schematic, and license commands.

## Checklist
- [ ] Wire-format keys remain snake_case.
- [ ] `public-api.ts` exports are intentional and consistent.
- [ ] Schematics/`ng-add` still work when setup is affected.
- [ ] Build and affected specs pass.
