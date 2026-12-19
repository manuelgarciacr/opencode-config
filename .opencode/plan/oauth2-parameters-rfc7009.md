# Plan: OAuth2 parameters — RFC 7009 alignment + compile-time key checks

## Goal
- Add the RFC 7009 revocation `token` parameter.
- Align `revocationParameters` with RFC 7009.
- Add compile-time guarantees that endpoint/method parameter-name arrays only contain keys of `IOAuth2Parameters`.
- Refactor comments in the two files called out (`IOAuth2Parameters.ts`, `_createParameters.spec.ts`) and keep related comments consistent.
- Add test coverage for the new parameter and the endpoint key lists.

## Files to change
- `projects/ngx-oauth2-oidc/src/domain/model/IOAuth2Parameters.ts` (primary)
- `projects/ngx-oauth2-oidc/src/functions/_createParameters.ts` (validator + header comment consistency)
- `projects/ngx-oauth2-oidc/src/functions/_createParameters.spec.ts` (tests + comment/header cleanup)
- `projects/ngx-oauth2-oidc/src/domain/index.ts` (re-export the new endpoint parameter-name constants)

`public-api.ts`: only add these constants if consumers need them (repo convention: "add new symbols there and to `public-api.ts` only when consumers need them"). User requested export from `domain/index.ts`.

## Planned changes

### 1) `IOAuth2Parameters.ts` (domain model)
- Add `token?: string` to `IOAuth2Parameters` with an RFC 7009 revocation comment, e.g. `// revocation request IETF [RFC7009, Section 2.1]` (wire name is `token` per RFC 7009).
- Keep/clarify `token_type_hint` comment to explicitly reference RFC 7009 revocation (`access_token` | `refresh_token`).
- Align revocation list to RFC 7009:
  - `revocationParameters = ['token', 'token_type_hint'] as const ...`
  - remove `access_token` / `refresh_token` from this list (they are token response/request names in RFC 6749, not RFC 7009 revocation request parameter names).
- Add compile-time key validation to all four lists using `satisfies` (preserve `as const` for literal typing):
  - `as const satisfies readonly (keyof Omit<IOAuth2Parameters, "filter">)[];`
  - apply to `authorizationParameters`, `tokenParameters`, `verifyTokenParameters`, `revocationParameters`.
- Refactor comments:
  - make the file header describe that it defines standard OAuth2/OIDC parameter names/types and endpoint parameter-name lists used for filtering.
  - normalize section comments for the four exported lists (consistent "standard parameter names for ..." wording, mention RFC where relevant: auth/token RFC 6749/OIDC context as applicable, revocation RFC 7009).

### 2) `_createParameters.ts` (runtime validator/factory)
- Add `token: isString` to `parameterValidators` (keeps runtime validation in sync with the interface; `parametersKeys` derives from this object so it updates automatically).
- Refactor the top/header comment to accurately describe this file (validated OAuth2 parameter object factory / runtime validators), not "OAuth2 parameters interface".
- Keep existing validation/error/cause behavior unchanged (`cause: "oauth2 createParameters"`).

### 3) `_createParameters.spec.ts` (tests)
- Update header comment to reflect coverage (createParameters validation + filter + endpoint parameter-name lists).
- Add `token` to the "valid parameters" / type acceptance coverage as appropriate (string value accepted; invalid type rejected like other string params).
- Add a focused block for endpoint key lists:
  - import `authorizationParameters`, `tokenParameters`, `verifyTokenParameters`, `revocationParameters` from `../domain/model/IOAuth2Parameters` (deep import is fine for internal spec; no barrel/public-api change).
  - assert every entry is present in `parametersKeys` (runtime coherence with validator).
  - assert `revocationParameters` matches RFC 7009 shape (`token`, `token_type_hint`) and does not include `access_token`/`refresh_token` (guards the intentional alignment).
  - optional but useful: `new Set(list).size === list.length` per list to catch duplicates.
- Add/adjust a `filter` case that uses a real endpoint list (e.g. `createParameters({ token: "t", token_type_hint: "access_token", client_id: "c" }).filter(revocationParameters)` returns only the revocation params). This also type-checks the list against `filter(...)`.

## Verification (after implementation, when user switches out of Plan mode)
- `npx ng build ngx-oauth2-oidc`
- `CHROME_BIN=/snap/bin/brave npx ng test ngx-oauth2-oidc --no-watch --no-progress --browsers=ChromeHeadless --include='src/functions/_createParameters.spec.ts'`
- (optional broader) `npm run test:ci` / license checks as needed.

## Notes / risks
- The `satisfies readonly (keyof Omit<IOAuth2Parameters, "filter">)[]` check enforces "keys exist in `IOAuth2Parameters`" at compile time; it does not prove endpoint correctness beyond that.
- `revocationParameters` currently contains `access_token`/`refresh_token` and omits `token`; this is the intentional RFC 7009 alignment called out by the user.
- `parametersKeys` is derived from `parameterValidators`, so adding `token` to the validator is required for runtime consistency and for the new tests.
