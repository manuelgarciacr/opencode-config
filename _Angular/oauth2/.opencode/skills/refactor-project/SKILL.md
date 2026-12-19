---
name: refactor-project
description: Use when refactoring code in the oauth2 project. Provides project-specific refactoring guidance for the ngx-oauth2-oidc library.
---

# Refactor Project (oauth2)

## When to use
- When refactoring the ngx-oauth2-oidc library codebase
- When making changes to OAuth2/OIDC configuration, services, or domain models
- When renaming symbols or changing behavior specific to this OAuth2 implementation

## Workflow

1. **Understand the OAuth2 Domain**
   - Read domain interfaces: `IOAuth2Config`, `IOAuth2Options`, `IOAuth2Metadata`, `IOAuth2Parameters`
   - Understand config keys in snake_case: `discovery_endpoint`, `authorization_endpoint`, `client_id`, `redirect_uris`
   - Follow library patterns: tree-shakable, `sideEffects: false`, static named exports

2. **Check Public API Impact**
   - Identify changes affecting `projects/ngx-oauth2-oidc/src/public-api.ts`
   - Check barrel exports and type re-exports
   - Note any config key changes (keep snake_case wire format)

3. **Refactor**
   - Preserve OAuth2/OIDC wire format compatibility
   - Keep `sideEffects: false` in library config
   - Maintain tree-shakable structure with ng-packagr
   - Follow naming conventions: interfaces with `I` PascalCase, type aliases with `Type` suffix

4. **Update Dependent Code**
   - Rebuild library: `npm run build ngx-oauth2-oidc`
   - Update schematics if API changed
   - Ensure `ng-add` still works with `provideOAuth2()`

5. **Verify**
   - `npx ng build ngx-oauth2-oidc` before testing
   - Run license checks: `npm run test:license01`, `test:license02`, `test:license03`
   - Focus specs: `CHROME_BIN=/snap/bin/brave npx ng test --include='**/<spec>.spec.ts'`
   - Type check: `npx tsc -p projects/ngx-oauth2-oidc/tsconfig.spec.json --noEmit`

## Checklist
- [ ] OAuth2 wire format (snake_case) preserved
- [ ] Library builds successfully
- [ ] Public API exports unchanged or updated consistently
- [ ] License headers respected
- [ ] Tests pass
- [ ] `ng-add schematic` still functional
