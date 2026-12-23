# Spartacus Upgrade Handoff Schema

Accept analyser input only when it contains `schemaVersion: "1.0"`, repository revision, exact source/target versions, status, stable finding IDs, evidence, recommended actions, required decisions, verification, backend dependencies, proposed commands, and missing evidence.

Reject or return for clarification when:

- the handoff status is `blocked-on-evidence` for the requested patch;
- a finding lacks evidence or a required security/backend decision;
- source/target versions or repository revision are ambiguous;
- the handoff contains secrets, tokens, cookies, personal data, or private endpoint credentials.

Preserve every analyser finding ID in the decision pack and final status. End with this shape:

```json
{
  "schemaVersion": "1.0",
  "repository": {
    "root": "/absolute/path",
    "revision": "branch-or-commit"
  },
  "source": {
    "storefront": "exact-version",
    "backend": "exact-version-or-unknown"
  },
  "target": {
    "storefront": "exact-version",
    "backend": "exact-version-or-unknown"
  },
  "status": "approval-pending",
  "findings": [],
  "backendDependencies": [],
  "proposedCommands": [],
  "missingEvidence": [],
  "implementation": {
    "approvedFindingIds": [],
    "completedFindingIds": [],
    "changedFiles": [],
    "commandsRun": [],
    "verification": [],
    "skippedChecks": [],
    "residualRisks": []
  }
}
```

Allowed implementer status values are `approval-pending`, `dry-run-complete`, `implementation-in-progress`, `verification-pending`, `completed`, and `blocked`.
