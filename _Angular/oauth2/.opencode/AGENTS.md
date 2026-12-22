## Stack
- Angular 18+ library workspace (ng-packagr), TypeScript, RxJS.
- No default project: pass `<project>` to `ng build`, `ng serve`, and `ng test`.

## Project map
- Deliverable: `projects/ngx-oauth2-oidc` (`src/public-api.ts` is the only entry point).
- Sandbox apps (gitignored, local only): `projects/sandbox-sta` (standalone), `projects/sandbox-mod` (NgModule).
- The `ng-add` schematic registers `provideOAuth2()` in `app.config.ts` (standalone) or `app.module.ts` (NgModule).

## Rules
- Do not commit unless explicitly asked. Commit message: brief, English, one line.
- Propose diffs, not full files.
- Run only affected specs, never the full suite.
- Library code uses standalone Angular APIs; do not introduce NgModules in `projects/ngx-oauth2-oidc`. `projects/sandbox-mod` exists only to test `ng-add` NgModule registration.
- Keep changes consistent with existing naming, structure, and code style.

## Code style
- 4 spaces, double quotes, and semicolons.
- End statements with `;`, but never write `;` immediately before or after `}`. No trailing semicolon at the end of a block or file.`
- Use a one-line `if` only when there is no `else` and a single statement.
- Start new `.ts` files with the license header followed by one blank line.
- Use JSDoc with `@param`/`@returns` for parameter-heavy helpers.

## Build and test
- Use the `oauth2-build` skill for build, test, license, and verification commands.
