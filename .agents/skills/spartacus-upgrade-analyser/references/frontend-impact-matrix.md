# Frontend Upgrade Impact Matrix

Use these workstreams when producing the analyser report:

| ID | Workstream | Evidence | Applicability | Complexity | Recommended action | Required decision | Proposed verification |
|---|---|---|---|---|---|---|---|
| FE-001 | Runtime/packages | Node, package manager, Angular, TypeScript, RxJS, Spartacus packages | required/recommended/not needed/needs evidence/already addressed | straightforward/moderate/complex | exact package-family recommendation | package/runtime approval | version and build checks |
| FE-002 | Angular migration | Angular CLI, tsconfig, builders, deprecated APIs |  |  | dry-run and manual-fix recommendation | migration approval | compile and tests |
| FE-003 | Spartacus/CX migration | imports, providers, feature libraries, CMS mappings, config |  |  | package/API recommendation | rollout decision | build and behavior checks |
| FE-004 | Auth/identity | flow, issuer/audience, subject mapping, clients, interceptors, OCC config |  |  | auth recommendation only | backend/security approval | login, callback, identity and logout checks |
| FE-005 | OCC/backend contracts | adapters, connectors, endpoints, DTO assumptions |  |  | contract recommendation | backend dependency | endpoint checks |
| FE-006 | CMS/SmartEdit | CMS mappings, preview config, page slots/components |  |  | mapping recommendation | content/SmartEdit decision | preview and navigation checks |
| FE-007 | SSR/build/deploy | server entry, prerender, builders, CCv2 config |  |  | build/deployment recommendation | operations approval | browser/server build |
| FE-008 | Tests/smoke | unit, e2e, lint, build, browser evidence |  |  | coverage recommendation | test-scope approval | exact proposed checks |
