# Microsoft Entra ID concepts

Entra ID is a cloud identity provider and directory. It authenticates identities and issues tokens for applications. Authorization is evaluated by the target service.

| Concept | Meaning |
|---|---|
| Tenant | Dedicated directory and identity boundary |
| Subscription | Azure resource management and billing boundary associated with a tenant |
| Member / guest | User relationship to the directory; not an automatic privilege level |
| Security group | Groups identities for access assignment |
| Microsoft 365 group | Collaboration membership and shared resources |
| Service principal | Application identity in a tenant |
| Managed identity | Azure-managed workload identity, avoiding stored application credentials |
| Entra role | Directory administration permissions |
| Azure RBAC | Azure resource permissions at management group, subscription, resource group or resource scope |

## Authentication and authorization
Authentication proves identity. Authorization decides what an authenticated identity may do. OAuth 2.0 is an authorization framework; OpenID Connect adds authentication. SAML supports federated sign-in.

## MFA and passwordless
MFA requires multiple factors. Passkeys/FIDO2 and Windows Hello for Business can provide phishing-resistant authentication. Authenticator phone sign-in is another passwordless option. Authentication methods policy determines allowed methods; Conditional Access can enforce requirements for eligible licensed users.

## Entra Domain Services
Provides managed domain join, LDAP, Kerberos and NTLM for compatible legacy workloads without managing domain controllers directly. It is distinct from Entra ID and self-managed AD DS. Deployment is billable; evaluate networking, DNS, synchronization and legacy protocol requirements first.

## Zero Trust
Verify explicitly, use least privilege and assume breach. Prefer scoped groups, managed identities, phishing-resistant authentication and auditable privileged access.

References: [Entra fundamentals](https://learn.microsoft.com/en-us/entra/fundamentals/), [Authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/), [Domain Services](https://learn.microsoft.com/en-us/entra/identity/domain-services/).
