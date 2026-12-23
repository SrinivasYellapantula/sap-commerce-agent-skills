# Implementing Composable Storefront 221121.10 to 221121.15

Use this reference only after the analyser handoff is accepted and the relevant patch is approved. Apply the documented release gates separately: `.10 -> .11 -> .13 -> .15.1`.

## Package gates

At each approved gate:

1. Re-check the current update guide, compatibility matrix, rollout tables, and fixed issues.
2. Align all `@spartacus/*` packages on the documented tilde range and preserve one package manager and lockfile.
3. Verify `AppRoutingModule` comes from `@spartacus/storefront` and `compilerOptions.isolatedModules` is `true` where applicable.
4. Use the corrected `.15.1` patch rather than `.15.0`.
5. Inspect generated/manual diffs and pass the approved compile/build and focused tests before advancing.

Dependency installation, schematics, lockfile changes, and deletion of `node_modules` remain subject to the approval gates in `SKILL.md`.

## Rollout implementation

- Remove a non-configurable toggle only after custom code has been adapted to the active behavior.
- In custom positive/negative template branches, retain exactly the active branch. Do not remove both guards and render both branches.
- If the prior toggle value was `false`, treat the adaptation as behavior-changing and require focused regression coverage.

Evaluate configurable candidates only when the handoff marks them applicable:

- `.11`: `useEnhancedSecurePasswordValidators`, `enableRemoveVoucherEndpoint`, `showRequiredAsterisks`, `enableExpiredRefreshTokenHandlers`.
- `.13`: `productListItemSummaryReadMore`, `showSortFieldsOnlyAtTop`, `enableCartReloadOnContextChange`, `opfPaymentVerificationCheckProcessingCartOnErrorOnly`.
- `.15`: `authorizationCodeFlowByDefaultCsrfTokenRefresh`, `searchBoxRecentSearchesRemoval`, `cdsBottomHeaderSlotAdjustPosition`, `redirectOnlyOnTrueNavigationEnd`, `pageLinkSanitizeCanonicalUrl`, `opfUseDestroyRef`, `enableHierarchicalAddressFormat`, `opfCheckoutUseUpdatePaymentTransaction`, `propagateLogoutToAllTabs`, `asyncAuthConfigInitializer`.

## Authorization and identity approval gate

Before changing authentication, require a recorded decision covering:

- architecture: SAP authorization server custom login, external IdP, CDC, SSO gateway, PunchOut, or mixed flow;
- issuer, audience, client ID/type, grant, PKCE, scopes, redirect/logout URIs, cookies, and callback context;
- mapping among OAuth `sub`, external IdP subject, customer UID, employee UID, email, B2B unit, base site, and tenant;
- ownership of OAuth client, allowed hosts, claim mapping, account linking, identity migration, and backend placeholder providers.

Do not introduce a public no-secret client for confidential, technical, native, or external-SSO clients without architecture evidence. Do not log or persist tokens, secrets, cookies, or personal identity claims during verification.

## Coupled hotspots

- PunchOut: preserve the intended bearer-header precedence and verify setup, session, cart, requisition, expiry, logout, and multi-tab behavior without replacing the project's SSO architecture.
- SSR/routing: verify `AppRoutingModule`, server builder and entry point, hydration, browser-only API guards, site-context selection, rendering cache, public assets, canonical URLs, redirects, and server error handling.
- Backend-owned blockers: keep OAuth client data, authorizationserver/resourceserver exposure, forwarded-host/CDN behavior, login-page placeholders, allowed hosts, endpoint rollout, and duplicate backend controller registration in `backendDependencies`; do not edit them from this skill.

## Verification

Use non-production identities and verify login, callback, account resolution, site/unit context, refresh, expiry, cross-tab logout, federated login, PunchOut, SSR, cart context changes, vouchers, OPF, and accessibility only where the project evidence marks them applicable.

At each release gate run the approved static scan, dependency resolution, compile/browser build, focused unit tests, SSR build when enabled, applicable browser smoke tests, and CCv2 readiness checks before proceeding. Roll back only the current gate's package, lockfile, config, and code changes; non-configurable behavior requires a package rollback or an approved compatibility patch.
