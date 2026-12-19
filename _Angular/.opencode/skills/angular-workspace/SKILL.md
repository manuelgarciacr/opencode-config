---
name: angular-workspace
description: Use when working with Angular projects in the workspace. Provides guidance on Angular CLI conventions, library patterns, ng-add schematic setup, and domain modeling following the project's AGENTS.md.
---

# Angular Workspace

## When to use
- When starting a new Angular project or adding features to existing ones
- When needing guidance on library setup, schematic patterns, or domain modeling
- When reviewing code against project conventions

## Workflow

### 1. Project Structure
- Library entrypoint is `projects/ngx-oauth2-oidc/src/public-api.ts`
- `src/domain` and `src/functions` are internal until re-exported
- `ng-add` schematic registers `provideOAuth2()` in `app.config.ts` or `app.module.ts`
- Library uses tree-shakable format with `sideEffects: false` and static named exports

### 2. Naming Conventions
- **Domain interfaces**: `I` + PascalCase (`IOAuth2Config`, `IOAuth2Options`, `IOAuth2Metadata`, `IOAuth2Parameters`)
- **DTOs**: plain `Schema` (no `I` prefix)
- **Type aliases**: lower camelCase with `Type` suffix (`urlType`, `parameterType`, `customParametersType`)
- **DI tokens and constants**: `UPPER_SNAKE_CASE` (`OAUTH2_CONFIG_TOKEN`)
- **Key lists**: lower camelCase + `Names` (`optionsNames`, `metadataNames`)
- **Library helpers/factories**: lower camelCase arrow consts (`provideOAuth2`, `discovery`, `mountUrl`, `getParameters`)
- **Schematic rule factories**: named functions (`ngAdd`, `ngSchematic`)
- **Classes**: PascalCase
- **Library files**: kebab-case with role suffix (`oauth2.service.ts`, `provide-oauth2.ts`)
- **Domain models**: mirror their interface (`IOAuth2Options.ts`) and sit beside `types.ts`
- **OAuth/OIDC config keys**: wire-style snake_case (`discovery_endpoint`, `authorization_endpoint`)

### 3. Code Style
- `.editorconfig` sets 4 spaces, double quotes, and semicolons
- Use `;` between consecutive statements when previous doesn't end with `}`
- Never write `;` immediately after `}`
- No semicolon after last statement in a block or end of file
- One line `if` when no `else` and only one command
- Start every new TS file with license header, followed by one blank line before imports
- License: `SPDX-License-Identifier: MIT` and `Copyright (c) ... Manuel García Criado`

### 4. Build/Verify Commands
- `ng build ngx-oauth2-oidc` before Karma tests after API changes
- `npm test` / `npm run test:ci` hardcode `CHROME_BIN=/snap/bin/brave`
- Focus one spec with: `CHROME_BIN=/snap/bin/brave npx ng test --include='src/lib/provide-oauth2.spec.ts'`
- Schematics build: `npm --prefix projects/ngx-oauth2-oidc run build`
- License checks: `npm run test:license01`, `test:license02`, `test:license03`

### 5. Gotchas
- `sandbox:*` scripts are destructive: `removeProject.sh` deletes projects, `sandbox:link` installs local dist
- Keep `sideEffects: false` and static named exports
- Library packaged by ng-packagr for tree-shanking

## Checklist
- [ ] License header present with current year
- [ ] `SPDX-License-Identifier: MIT` included
- [ ] `sideEffects: false` in library angular.json
- [ ] Named exports in `public-api.ts`
- [ ] Proper naming conventions followed
- [ ] Build passes before testing
