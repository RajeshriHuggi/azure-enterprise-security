# Fictional enterprise identity architecture

```mermaid
flowchart TD
 U[Employee] --> E[Microsoft Entra ID]
 A[Dedicated administrator] --> E
 E --> C[Authentication and access policy evaluation]
 C --> T[Token issuance when allowed]
 T --> R[Azure resource provider]
 T --> S[Enterprise application]
 R --> B[Azure RBAC authorization]
 S --> P[Application authorization]
 A -. eligible role activation .-> J[PIM where licensed]
 J -. role assignment .-> B
 E --> L[Sign-in and audit logs]
```

This is a conceptual diagram, not a deployed topology. PIM controls eligible privileged assignments, not all sign-ins. Conditional Access evaluates applicable signals before granting access; the target service separately authorizes actions. Use dedicated administrative accounts, monitored emergency access, scoped roles and workload identities. Premium features require appropriate licensing.
