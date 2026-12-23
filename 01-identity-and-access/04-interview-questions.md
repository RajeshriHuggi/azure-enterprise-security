# Senior-level interview questions

**1. Entra ID vs AD DS?** Entra ID is cloud identity and token-based access; AD DS provides domain services including Kerberos, LDAP and Group Policy. Entra Domain Services supports selected legacy domain capabilities as a managed service.

**2. Tenant vs subscription?** A tenant is a directory boundary; subscriptions organize Azure resources and billing and trust an associated tenant.

**3. Entra roles vs Azure RBAC?** Directory roles administer directory objects; Azure RBAC authorizes resource actions at assigned scopes.

**4. How would you design least privilege across hundreds of subscriptions?** Use management group hierarchy, group-based scoped assignments, eligible PIM roles where licensed, separate duties, periodic reviews and audited exceptions. Azure Policy governs resource compliance rather than granting user access.

**5. User signs in but cannot see a VM.** Check tenant, subscription, effective RBAC, scope, group membership, PIM activation, deny assignments and token refresh. OS login is a separate authorization and network problem.

**6. MFA is registered but not prompted.** Check applicable Conditional Access policy, exclusions, report-only mode, authentication details and prior MFA claims. Registration is not enforcement.

**7. How do you secure administrator accounts?** Separate admin identities, least privilege, phishing-resistant MFA, PIM, monitored emergency access and audit logs. Stage policy changes and test recovery.

**8. Service principal vs managed identity?** Both represent workloads; managed identities remove the need to manage credentials for supported Azure workloads. Scope permissions tightly.

**9. When would you choose Entra Domain Services?** For compatible legacy domain-dependent workloads when managed domain capabilities suffice. Evaluate DNS, network, synchronization, feature limitations and cost.

**10. A new group assignment is not effective.** Confirm group type, membership, scope, effective permissions and propagation. Refresh authentication; investigate inherited denies and avoid granting broad access as a workaround.

**11. How do you handle a Conditional Access lockout?** Use pre-established emergency access and authorized recovery procedures; inspect policy impact, roll back the offending change and document RCA. Test policies in report-only before enforcement.

**12. How would you investigate suspicious sign-ins?** Review sign-in and audit logs, risk signals where licensed, application and device context. Follow incident response procedures, revoke sessions or disable compromised identities when authorized, and preserve evidence.
