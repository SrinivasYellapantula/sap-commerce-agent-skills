---
name: spartacus-upgrade-analyser
description: Analyze SAP Commerce composable storefront / Spartacus upgrade impact from a current frontend version to a target SAP Commerce Cloud or Composable Storefront patch. Use for Angular, Node, TypeScript, RxJS, Spartacus/CX package, CMS mapping, OCC contract, OAuth/authorizationserver, SmartEdit, SSR, build, lint, and runtime compatibility analysis using SAP Help, official compatibility guidance, user-provided SAP PDFs/KBAs, and storefront code evidence; produce a Markdown plus JSON upgrade handoff without implementing code.
---

# Spartacus Upgrade Analyser

## Overview

Turn a storefront codebase and target SAP Commerce / Composable Storefront version into an evidence-backed frontend upgrade matrix. This skill is frontend-only: analyse Angular, Spartacus/CX libraries, storefront configuration, OCC/auth integration, build tooling, SSR, and browser/runtime behavior. Do not implement code changes.

## Required Inputs

- Require a storefront root and target version. Accept SAP release labels such as `221121.21` and exact package patches such as `221121.21.0`; never normalize them to `2211.21.21`.
- Derive the current storefront version from `package.json`, lockfiles, Angular CLI config, `ng version` outputs, and installed `@spartacus/*` / `@cx-spartacus/*` packages when available.
- Accept backend target/version evidence, backend upgrade reports, and runtime smoke-test notes as integration context only.
- Use current official SAP Help and official SAP package/compatibility documentation for every run. Use user-provided SAP Help PDFs, SAP KBAs, exported SAP Notes, or local documentation folders as authorized inputs for that run; do not copy proprietary SAP text into reusable public skill files.
- If SAP for Me, SAP Notes, or customer-only KBAs are needed, ask the user to provide authorized exports. Never ask for, store, or expose SAP credentials, cookies, or tokens.

## Reference Routing

- When the backend path crosses `2211-jdk21.11` through `2211-jdk21.15`, read [references/2211-jdk21-11-to-15.md](references/2211-jdk21-11-to-15.md) before assessing frontend integration impact.
- When the storefront path crosses `221121.10` through `221121.15`, read [references/221121-10-to-15.md](references/221121-10-to-15.md) for the documented `.10 -> .11 -> .13 -> .15.1` prerequisites, package-patch rules, rollout evidence, authentication coupling, and regression hotspots.
- When the storefront path crosses `221121.17` through `221121.21`, read [references/221121-17-to-21.md](references/221121-17-to-21.md) and preserve the staged `.15 -> .17 -> .18 -> .20 -> .21` path.
- Do not infer a Composable Storefront package target from SAP Commerce SmartEdit's Angular/Node/npm tables. Maintain separate baselines and matrices for external storefront and custom SmartEdit code.
- Preserve SAP's exact preview and release labels, especially the `2211-jdk21.12` preview/rollout references associated with the .14 line.

## Workflow

1. Reconfirm the frontend baseline.
   - Record Angular, Node, npm/yarn/pnpm, TypeScript, RxJS, Zone.js, Sass, Cypress/Playwright/Karma/Jest, and browserlist clues.
   - Record Spartacus/CX packages and versions, including feature libraries, schematics, storefront styles, ASM, CDC/Gigya, SmartEdit, organization, product configuration, checkout, order, user/account, B2B, cart, search, and SSR packages.
   - Record project shape: Angular workspace, apps/libs, SSR/server entry points, custom feature modules, CMS component mappings, custom OCC adapters/connectors, guards, interceptors, ngrx state, translations, styles/themes, and environment config.

2. Build an official source ledger.
   - Search current SAP Help for the exact source-to-target path, including Composable Storefront update guides, release notes, compatibility matrices, Angular update requirements, Node/package manager guidance, OAuth/security changes, SmartEdit integration, OCC contract changes, SSR changes, and feature-library migration notes.
   - Include user-provided PDFs/KBAs as `user-provided authorized` evidence, but use them as inputs rather than the only source.
   - Prefer official SAP Help, SAP package docs, Angular official update guides, and package changelogs over blogs or community posts.
   - Record source title, version scope, affected package/module, concrete change, expected migration command or manual action, and whether a dry-run or read-only scan is possible.
   - For every crossed release gate, open the update page, fixed-issues page, feature-update rollout phases, accessibility rollout phases, compatibility matrix, and release-information page. Treat SAP-generated custom PDFs as authorized snapshots, not substitutes for re-checking live rollout and compatibility data.

3. Filter docs through project evidence.
   - Match SAP/Angular changes to actual imports, configuration providers, modules, routes, CMS mappings, OCC endpoint usage, authentication config, environment files, custom adapters/connectors, and build scripts.
   - Search for removed/deprecated Spartacus APIs and changed package names. Include import scans and call-site scans; do not stop at package versions.
   - Inspect every configured feature and accessibility toggle against its live rollout state for each crossed release. An `Activated (non-configurable)` toggle must be removed; when the project kept that toggle `false`, identify the affected code and behavior that now needs adaptation.
   - Check OAuth/authorizationserver alignment against the upgraded backend: no legacy implicit/password assumptions, browser clients should use authorization code with PKCE when applicable, OCC calls should send bearer JWTs expected by the new backend, and backend base URLs should point at the correct webapps.
   - For custom authorizationserver login pages, inspect whether the storefront must provide extra authorization-code request context such as base site, language, storefront domain, or a context token for backend `LoginPageUriPlaceholderProvider` resolution. Verify that the configured client id, registered redirect URI, custom login route, `ui_locales`, and any project parameters match the backend `OAuthClientDetails.loginPageUri` placeholders and allowed-host configuration.
   - Treat authorization and identity mapping as coupled security decisions. Do not infer that email, customer UID, OAuth subject, employee UID, or external IdP subject are interchangeable. Record issuer, audience, client, subject/claim mapping, base-site/tenant context, B2B unit resolution, and account-linking behavior as evidence; hand off any proposed mapping, client, grant, redirect, PKCE, or token-storage change for explicit backend/security approval.
   - Check runtime-sensitive areas: SSR hydration/build, SmartEdit preview, CMS component mapping, route guards, interceptors, local storage/session storage auth behavior, CORS assumptions, custom checkout/cart/order flows, B2B org/user flows, language/currency/base-site config, and public asset paths.
   - Mark a change `not needed` only with repository evidence; otherwise use `needs evidence`.

4. Classify work.
   - Applicability: `required`, `recommended`, `not needed`, `needs evidence`, or `already addressed`.
   - Complexity: `straightforward`, `moderate`, or `complex`.
   - Treat Angular major upgrades, Node/runtime jumps, lockfile churn, authentication changes, custom Spartacus overrides, SSR, SmartEdit, custom OCC contracts, and backend integration changes as complexity multipliers.

5. Produce the upgrade brief.
   - Separate package/runtime updates, Angular migrations, Spartacus/CX migrations, custom code migrations, authentication/OAuth, OCC/backend integration, CMS/SmartEdit, SSR/build, styling/assets, tests, deployment/CCv2, and unknowns.
   - Include a recommended sequence: baseline capture, package-manager decision, migration dry-run, dependency update, compile/lint, unit tests, SSR/build, local backend integration, browser smoke tests, and CCv2 readiness.
   - Include a risk register and precise next evidence needed.
   - End with a valid JSON handoff matching [references/handoff-schema.md](references/handoff-schema.md) for `$spartacus-upgrade-implementer`.

## Mandatory Scans

- Package scan: `package.json`, lockfiles, Angular config, `tsconfig*`, builder config, `browserslist`, `.nvmrc`, `.node-version`, Docker/CI files, and scripts.
- 221121.10-.15 package scan: verify the staged `.10 -> .11 -> .13 -> .15.1` path, use `~` rather than `^` for every `@spartacus/*` package, reject broken `.15.0`, verify `AppRoutingModule` from `@spartacus/storefront`, and restore `compilerOptions.isolatedModules` to `true` if an older workaround set it to `false`.
- 221121.17-.21 package scan: verify `.15 -> .17 -> .18 -> .20 -> .21`, RBSC access, tilde-pinned package families, the `.18` `i18next-resources-to-backend` `^1.2.2` prerequisite, `isolatedModules: true`, clean dependency installation, and lockfile consistency.
- Spartacus API scan: imports from `@spartacus/*`, `@cx-spartacus/*`, custom extensions of Spartacus classes, custom providers, `ConfigModule.withConfig`, `provideConfig`, routing config, feature toggles, CMS mappings, and converter/normalizer/custom adapter classes.
- Angular migration scan: deprecated Angular APIs, module/provider patterns affected by the target Angular version, RxJS call shapes, TypeScript strictness, Sass/build builder changes, and testing builder changes.
- Auth/OCC scan: OAuth client config, token flow assumptions, interceptors, OCC base URL/webroot, `/authorizationserver` and `/resourceserver` expectations, CORS/origin assumptions, backend endpoint contract changes, custom login routes, authorization request parameters, `ui_locales`, base-site/language propagation, and compatibility with backend `OAuthClientDetails.loginPageUri` placeholders.
- 221121.11-.15 auth scan: check `authorizationCodeFlowByDefault`, `incrementProcessesCountForMergeCart`, `dispatchLoginActionOnlyWhenTokenReceived`, `cdsLoginEventsToken`, CSRF-token refresh, asynchronous auth configuration initialization, expired-refresh-token handlers, logout propagation across tabs, federated-login session refresh, and custom PunchOut/AuthHttpHeader interactions. Require a public client with no secret only when the storefront actually adopts SAP authorization-code flow; keep external SSO architectures explicit.
- 2211-jdk21.11-.15 coupled scan: public redirect host and cookie scope behind CDN/proxy; built-in and custom login-page placeholders; affected wishlist calls using `sortId`; effective rollout state of wishlist and B2B organization endpoints; and backend startup readiness after Spring 6.2.19 duplicate-registration behavior is restored.
- SmartEdit scope scan: when custom SmartEdit code is present, analyse its Angular 21/Fundamental NGX/Node/pnpm/TypeScript/build migration separately from the external storefront and use the SAP Commerce update-line library tables only for SmartEdit.
- Runtime feedback scan: when a build/runtime error appears, convert the failing symbol, package, route, DI token, provider, or endpoint into a project-wide scan pattern and add it to the residual matrix.
- Rollout-template scan: when a toggle becomes non-configurable, inspect every custom use of `*cxFeature`, `cxFeature`, or equivalent guards. Preserve only the now-active branch and delete the inactive branch; flag templates that render both branches or leave empty accessibility elements.
- 221121.17-.21 regression scan: cover custom-login site isolation, CMS theme selection, B2B shipping-address filtering, tab styling, order overview layout, search empty-query behavior, voucher apply, language reload, product configurator disabling, guest-cart merge on code-flow login, cart validation messages and slow-network resilience, form length, global messages, OAuth callback, maps, logout redirects, OPF payment/session behavior, and affected accessibility behavior when those capabilities exist.
- 221121.11-.15 regression scan: include SSR site-context selection and rendering cache overrides, authorization-code 403/CSRF failures, redirect-history pairing, canonical URL sanitization, cart reload on language/currency changes, PunchOut overwriting `AuthHttpHeader`, hierarchical addresses, voucher endpoint changes, OPF payment redirects/transactions, and accessibility focus regressions when the corresponding feature is present.

## Output Contract

Do not implement. End with:

1. A prioritized frontend upgrade change matrix.
2. Complex decisions for `$spartacus-upgrade-implementer`.
3. Not-needed changes with evidence.
4. Build/runtime feedback items requiring project-wide recheck.
5. Missing SAP/project inputs.
6. A valid JSON handoff block with no comments, no trailing commas, no secrets, and no private endpoint credentials.
