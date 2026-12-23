# Spartacus Upgrade Decision Pack Shape

Use this shape before implementation approval:

| Finding ID | Workstream | Applicability | Complexity | Recommendation | Files/families | Required decision | Verification | Rollback |
|---|---|---|---|---|---|---|---|---|
| FE-001 | Runtime/package alignment |  |  |  | `package.json`, lockfile, Node config | package/runtime approval | version/build checks | revert package/lockfile |
| FE-002 | Angular migration |  |  |  | Angular config, tsconfig, app code | migration approval | compile/tests | revert patch |
| FE-003 | Spartacus/CX migration |  |  |  | imports, config, feature modules | rollout decision | build/runtime smoke | revert patch |
| FE-004 | Auth/identity/backend integration |  | complex |  | environments, auth config, interceptors | backend/security approval | login, identity, token and OCC smoke | revert approved patch |
| FE-005 | OCC/backend contracts |  |  |  | adapters, connectors, DTOs | backend dependency | contract tests | revert patch |
| FE-006 | CMS/SmartEdit |  |  |  | CMS mappings, layout config | content/SmartEdit approval | page/navigation/preview smoke | revert patch |
| FE-007 | SSR/build/deploy |  |  |  | builders, server files, CI | operations approval | browser/server build | revert patch |
| FE-008 | Tests/smoke |  |  |  | test files and environments | test-scope approval | approved verification ladder | revert test-only patch |
