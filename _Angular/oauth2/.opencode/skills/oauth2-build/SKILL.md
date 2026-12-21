---
name: oauth2-build
description: Build, test, and gotcha commands specific to ngx-oauth2-oidc
---

# oauth2-build

## Build
- Rebuild the library before Karma: `npx ng build ngx-oauth2-oidc`
- Build schematics: `npm --prefix projects/ngx-oauth2-oidc run build`
- Run schematic tests: `npm run test:schematics` (Jasmine, no Karma)

## Test
- Run all tests: `npm run test` (schematics, `ngx-oauth2-oidc`, sandbox apps, and license checks).
- Run only the library Karma suite: `npm run test:oauth2`.
- Run an affected spec (preserve `--include`; `npm run test` does not pass it):
  `CHROME_BIN=/usr/bin/google-chrome npx ng test ngx-oauth2-oidc --no-watch --no-progress --browsers=ChromeHeadless --include='src/path/to/file.spec.ts'`
- License checks: `npm run test:license01`, `npm run test:license02`, `npm run test:license03` (they exit 0; inspect the output). They omit `projects/sandbox*`.
- Every `.ts` file under `projects/*/src` or `projects/*/schematics` needs `Copyright` and `SPDX-License-Identifier: MIT` lines.

## Gotchas
- `sandbox:*` scripts are destructive; do not use them for verification.
- The root depends on `file:dist/ngx-oauth2-oidc`; rebuild after API changes or a fresh checkout.
- No lint, format, pre-commit, or CI is configured.
