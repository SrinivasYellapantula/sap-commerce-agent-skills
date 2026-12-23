---
name: spartacus-upgrade-implementer
description: Prepare and implement SAP Commerce composable storefront / Spartacus upgrade work with explicit human approval gates. Use to turn a frontend upgrade analysis into a decision pack, compare migration approaches, run package-manager or Angular/Spartacus migration commands in dry-run/read-only mode first, patch approved Angular/Spartacus/OCC/auth/SSR/build changes, and verify with focused frontend builds, tests, and backend integration smoke checks.
---

# Spartacus Upgrade Implementer

## Overview

Convert an approved `$spartacus-upgrade-analyser` handoff into a frontend implementation decision pack first, and make code/config/package changes only after explicit approval. Treat a Spartacus upgrade as dependency, Angular, SAP library, custom code, backend contract, auth, build, SSR, and deployment work.

## Approval State Machine

1. `analysis received`
   - Read the analyser Markdown/JSON handoff, frontend root, target version, backend status, and any authorized SAP Help PDFs/KBAs.
   - Validate the handoff against [references/handoff-schema.md](references/handoff-schema.md), preserving its finding IDs and returning ambiguous or security-sensitive decisions for clarification.
   - Do not edit code, package files, lockfiles, configs, generated files, or run mutating commands.

2. `decision pack proposed`
   - Present package/runtime decisions, migration command plan, expected file families, backend integration assumptions, verification plan, rollback, and unresolved risks.
   - Ask for approval before dependency changes, Angular migrations, package manager installs, or code edits.

3. `migration dry-run approved`
   - Run only approved read-only or dry-run commands where available.
   - Capture outputs and turn them into a residual patch list. Do not apply generated migrations until approved.

4. `final implementation approval`
   - Edit only approved scope.
   - Preserve user changes and avoid unrelated formatting churn.
   - Verify with the narrowest meaningful commands first, then broaden to build/test/runtime smoke checks when approved.

## Command Gates

- Treat package installs, `ng update`, schematics, lockfile writes, build output generation, and formatter runs as mutating unless clearly dry-run.
- Treat deletion of `node_modules` as destructive and require explicit approval. Reject known withdrawn/broken package patches and use the documented fixed patch for the selected release.
- Prefer official SAP/Angular migration commands when documented, but review generated diffs; do not assume tool output is complete.
- Do not change backend code from this skill. Record backend dependencies and hand them back to the backend upgrade workflow.
- Do not commit secrets, environment credentials, private endpoint tokens, or copied SAP KBA/PDF contents.
- For network dependency resolution, ask for approval when package managers need registry access.

## Decision Workflow

1. Re-check the frontend evidence cited by the analyser.
   - Re-read relevant current SAP Help and Angular official guidance for the exact target.
   - Confirm package manager, lockfile, Node version, Angular version, Spartacus package families, and custom high-risk areas.

2. Split implementation into approval-sized patches.
   - Runtime/package alignment.
   - Angular migration.
   - Spartacus/CX API/config migration.
   - Auth/OAuth/backend integration.
   - OCC/custom adapter/connector updates.
   - CMS/SmartEdit/SSR/build fixes.
   - Test/smoke readiness.

3. For each complex patch, provide:
   - source evidence and project evidence;
   - candidate approaches;
   - recommendation;
   - touched files;
   - verification and rollback;
   - exact human decision needed.

4. After each approved patch, update the implementation status.
   - Record changed files, commands run, skipped verification, residual risks, and next approval item.

## Backend Update-Line Reference Routing

- When the backend crosses `2211-jdk21.11` through `2211-jdk21.15`, read [references/2211-jdk21-11-to-15-implementation.md](references/2211-jdk21-11-to-15-implementation.md) before preparing frontend patches.
- When the storefront crosses `221121.10` through `221121.15`, read [references/221121-10-to-15-implementation.md](references/221121-10-to-15-implementation.md) and preserve SAP's staged `.10 -> .11 -> .13 -> .15.1` gates.
- When the storefront crosses `221121.17` through `221121.21`, read [references/221121-17-to-21-implementation.md](references/221121-17-to-21-implementation.md) and implement one documented release gate at a time.
- Keep backend/operations dependencies visible and out of frontend edits: forwarded-header enablement, CDN cookie rewriting, OAuth client Impex, placeholder-provider beans, allowed hosts, endpoint rollout manifests, and duplicate backend controller registration.
- Keep SmartEdit Angular 21 work separate from the Composable Storefront dependency migration. Never use the SmartEdit library table as input to `ng update` or package-manager changes for the storefront.

## JDK21 / 2211 Backend Integration Guardrails

- OAuth/Auth: align browser OAuth with the upgraded backend authorizationserver/resourceserver model. Do not preserve implicit/password assumptions for browser clients. Treat PKCE/public-client changes as frontend/backend coupled decisions.
- OCC base URLs: verify the storefront points to the correct API host and webapp paths for the target backend, including `/occ`, `/authorizationserver`, and any custom OCC routes.
- Token handling: verify interceptors, refresh handling, anonymous/user token behavior, logout, SSO redirects, and storage assumptions against the target backend.
- Custom OCC contracts: scan custom adapters/connectors and generated DTO assumptions for backend route or response changes. Runtime HTTP failures must become project-wide connector/adapter scans.
- CMS/SmartEdit: verify component mappings, page slots, navigation, preview config, and SmartEdit integration after package migration.
- SSR/build: verify server bundle, prerender, browser-only API guards, asset paths, and deployment build commands separately from local dev-server success.
- Wishlist/rollout: change `sort` to `sortId` only in proven affected wishlist connectors and align tests with the backend contract. Require a backend decision for wishlist and B2B endpoint enablement instead of adding UI workarounds for intentionally disabled endpoints.
- Authorization redirects: test `ui_locales`, `ctx`, custom placeholder parameters, public host/port/path, session-cookie scope, multisite callbacks, and logout/refresh behavior as one coupled browser flow.
- Authorization-code prerequisites: when the approved architecture uses SAP authorization code, enable and verify the required rollout state; coordinate creation of a public backend OAuth client with no secret. Do not apply this client model to an external SSO or technical client without evidence.
- Auth hardening: evaluate CSRF refresh before login submission, asynchronous auth config initialization, expired-refresh-token handlers, and logout propagation to all tabs together with custom auth interceptors and PunchOut header handling.
- Identity mapping: do not change issuer, audience, client type, grant, redirect, PKCE policy, scopes, claim mapping, account linking, or the relationship among OAuth `sub`, external IdP subject, customer/employee UID, email, B2B unit, base site, and tenant without an explicit approved backend/security decision. Never solve an identity mismatch by silently switching the frontend lookup key.

## Known Frontend Hotspot Scans

- `package.json`, lockfiles, Angular workspace config, `tsconfig*`, `.browserslistrc`, `.nvmrc`, CI files, Dockerfiles, and deployment scripts.
- Imports from `@spartacus/*`, `@cx-spartacus/*`, Angular core/router/forms/common/http/platform-browser, RxJS, NgRx, and feature libraries.
- `ConfigModule.withConfig`, `provideConfig`, `provideDefaultConfig`, CMS component mappings, route config, feature toggles, i18n, layout config, and environment files.
- Custom services extending Spartacus services, adapters, connectors, converters, normalizers, guards, interceptors, facades, and ngrx effects/selectors.
- Browser APIs in SSR paths, direct `window`/`document`/`localStorage` usage, and third-party scripts.
- Styles/theme imports, Sass API changes, asset references, and storefrontlib styles.
- For every crossed release, inspect both live rollout tables. For a non-configurable toggle, patch custom code to the active behavior and remove the inactive branch before deleting the configuration key. Never strip a template guard from both branches.
- For `.17` through `.21`, verify RBSC access, aligned tilde-pinned package families, the `.18` `i18next-resources-to-backend` prerequisite, `AppRoutingModule`, `isolatedModules`, and a fresh lockfile generated by the approved package manager.
- Regress applicable auth, cart, search, voucher, language, configurator, maps, OPF, logout, order overview, and accessibility behavior described in the release reference.
- For `.11`, `.13`, and `.15`, inspect `spartacus-features.module.ts` against both live rollout tables, verify `AppRoutingModule`, keep `isolatedModules: true`, and use the documented fixed `.15.1` patch rather than `.15.0`.
- Turn relevant fixed issues into regression tests: auth-config races and expired-CSRF 403 handling, federated login, PunchOut/AuthHttpHeader, SSR site context and cache behavior, cart context changes, redirects, canonical URLs, hierarchical addresses, vouchers, OPF, and accessibility focus.

## Verification Ladder

Use the smallest approved useful step first:

1. Static scans and package/version checks.
2. At each documented release gate, install only after approval, inspect generated and manual diffs, run TypeScript compile or the Angular build, and resolve rollout/template changes before continuing.
3. Lint/unit tests if present and in scope.
4. SSR/server build if enabled.
5. Local dev startup.
6. Browser smoke tests against upgraded backend: home, login, product search/PDP, cart, checkout/order, account/order history, B2B org flows, CMS navigation/footer/header, SmartEdit preview if in scope.
7. CCv2/build pipeline readiness.

## Output Contract

Validate the analyser input and produce status JSON using [references/handoff-schema.md](references/handoff-schema.md). If approval is pending, end with the decision pack and the smallest clear decisions needed. If implementation was approved, end with changed files, verification, skipped checks, residual risks, and next steps. Never include secrets, tokens, cookies, personal data, or private endpoint credentials.
