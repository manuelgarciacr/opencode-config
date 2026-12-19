---
name: angular-conventions
description: Naming and code conventions for Angular libraries in this workspace
---

## Naming
- Domain interfaces: `I` + PascalCase.
- Type aliases: lowerCamelCase + `Type` suffix.
- DI tokens/constants: `UPPER_SNAKE_CASE`.
- Config-derived key lists: lowerCamelCase + `Names`.
- Library helpers/factories: lowerCamelCase arrow `const`s.
- Schematic rule factories: named functions.
- Library files: kebab-case with a role suffix; domain model files mirror the interface name.
- Wire-format config keys: snake_case (protocol-native).
- Schematic schema properties: camelCase.
- `index.ts` barrels: explicit named re-exports with `type` modifiers.

## Code conventions
- Errors and warnings include a cause that identifies the operation (for example, `oauth2 createParameters`).
- Do not silently rename existing public API spellings.
