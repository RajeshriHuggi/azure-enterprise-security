# Troubleshooting runbook

| Symptom | Checks | Safe resolution |
|---|---|---|
| User cannot sign in | Tenant, account status, error code, authentication logs | Correct identity or approved recovery |
| MFA registration fails | Allowed methods, group scope, device support | Correct scoped method policy |
| MFA not enforced | CA scope, report-only, existing claims | Validate policy before enforcement |
| RBAC access denied | Scope, assignment, group, PIM, deny, propagation | Correct least-privilege assignment |
| Passkey unavailable | Policy, browser/device, supported credential | Use supported configuration; record blocker |
| Logs missing | Permissions, filters, retention, ingestion | Adjust filters or authorized access |

Record symptom, timestamp, sanitized correlation reference, hypothesis, validation, resolution and prevention. Do not publish real identifiers or credentials.
