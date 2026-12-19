---
name: angular-workspace
description: Use when working with Angular library projects. Provides generic guidance on CLI workspace structure, ng-packagr library patterns, and ng-add schematic setup.
---

# Angular Workspace

## Library structure
- `projects/<lib>/src/public-api.ts` is the only entry point.
- Keep internal code (`src/domain/`, `src/functions/`, etc.) private until it is re-exported there.
- Preserve `sideEffects: false` and static named exports for ng-packagr tree-shaking.

## ng-add schematic
- Register the library's `provide*()` function in the target app.
- Standalone target: `app.config.ts`. NgModule target: `app.module.ts`.
- The schematic build is separate from the library build.

## Workspace conventions
- One `angular.json` can contain multiple projects (library + sandbox apps).
- Sandbox apps are for local testing only; do not ship them.
- Library specs resolve from `dist/`; rebuild the library before running Karma.
