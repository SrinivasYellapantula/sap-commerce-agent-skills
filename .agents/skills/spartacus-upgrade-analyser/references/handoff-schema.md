# Spartacus Upgrade Handoff Schema

The analyser ends with one JSON object using this stable shape. Use the same finding IDs in the Markdown matrix and JSON.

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
  "status": "ready-for-decision-pack",
  "findings": [
    {
      "id": "FE-001",
      "severity": "high",
      "workstream": "auth",
      "applicability": "needs evidence",
      "complexity": "complex",
      "evidence": ["file-or-source-reference"],
      "recommendedAction": "implementation recommendation only",
      "requiredDecision": "human or backend/security decision",
      "verification": ["proposed check"]
    }
  ],
  "backendDependencies": [],
  "proposedCommands": [],
  "missingEvidence": []
}
```

Allowed `status` values are `ready-for-decision-pack` and `blocked-on-evidence`. Allowed applicability and complexity values are defined in `SKILL.md`. Severity is `blocker`, `high`, `medium`, or `low`.

The analyser may propose commands but must not execute mutating commands. Do not include secrets, tokens, cookies, private keys, personal data, or private endpoint credentials.
