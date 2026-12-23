# Implementing Composable Storefront 221121.17 to 221121.21

Apply the upgrade as separate approved gates: `.15 -> .17 -> .18 -> .20 -> .21`. Do not jump directly across these releases merely because the final dependency range resolves.

## Gate checklist

For each release:

1. Re-check the live update guide, compatibility matrix, feature rollout table, accessibility rollout table, and fixed issues.
2. Confirm all `@spartacus/*` packages use the same documented tilde-pinned release.
3. Remove only toggles that are non-configurable at this gate. If the project had a toggle set to `false`, implement the active behavior first.
4. Search custom templates and classes for the removed toggle. Keep one active branch; remove the inactive branch and stale empty markup.
5. Perform the approved dependency install, inspect package and lockfile diffs, then compile/build and run focused tests before moving forward.

## Release-specific package work

- `.17`: start from supported `.15`, verify RBSC access, `AppRoutingModule`, and `isolatedModules: true`.
- `.18`: first set `i18next-resources-to-backend` to `^1.2.2` and install; then update Spartacus to `~221121.18.0`. Continue only after peer dependencies and the build are clean.
- `.20`: start from `.18`; keep `isolatedModules: true` and verify SSR error handling where SSR is enabled.
- `.21`: start from `.20`; update all Spartacus packages to `~221121.21.0` and perform the final rollout cleanup.

Deleting `node_modules` and reinstalling is a mutating/destructive action and requires explicit approval. Preserve the project's package manager and do not mix npm, Yarn, or pnpm lockfiles.

## Behavioral verification

Select tests based on project evidence:

- `.17`: custom login, CMS theme, B2B shipping addresses, tab styling.
- `.18`: order overview, search empty query, voucher application, language switching, configurator controls, guest-cart merge after code-flow login.
- `.20`: cart validation and slow-network behavior, form limits, global messages, OAuth callback, Google Maps, and quote warnings.
- `.21`: address-card title and configurable logout redirect.
- OPF: payment-session update, 409 fallback, redirect/APM return, authorization status, verification, and payment transaction behavior.

For removed accessibility toggles, inspect the rendered DOM and keyboard/screen-reader behavior, not only compilation. Empty `role="status"` elements and duplicate positive/negative template branches are regressions.

## Completion gate

Before declaring the upgrade complete, verify the exact frontend/backend pair in SAP's current compatibility matrix, run the production build and tests, and record any unsupported pairing as an explicit deployment decision.
