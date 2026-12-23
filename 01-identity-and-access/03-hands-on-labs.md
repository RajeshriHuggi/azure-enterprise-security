# Hands-on labs — proposed, not tested

## Prerequisites
Isolated test tenant, authorized administrator, separate test user, test subscription for RBAC, appropriate licenses and a supported authenticator/device. Never change production policies. Preserve emergency access and record existing settings. Portal labels may vary.

## Lab 1 — Explore tenant
1. Open https://entra.microsoft.com and switch to the test directory.
2. Open Entra ID > Overview; inspect tenant properties and licenses.
3. Open Users and Groups; inspect existing test objects.
Expected: correct test directory identified. Record only redacted evidence. No cleanup needed.

## Lab 2 — Users and groups
1. Entra ID > Users > New user > Create new user.
2. Create a cloud-only lab user with a temporary password; do not publish it.
3. Groups > New group; select Security and Assigned membership; name it lab-azure-readers.
4. Add the lab user as member. Sign in using a separate browser session and change the temporary password.
Expected: group membership visible and user can authenticate. Cleanup after all labs: remove membership, delete lab group and user.

## Lab 3 — MFA
1. Entra ID > Protection > Authentication methods > Policies; inspect Microsoft Authenticator settings.
2. If authorized, enable for the dedicated lab group only; preserve existing configuration.
3. Sign in as lab user at https://mysignins.microsoft.com/security-info and register Authenticator.
4. If Entra ID P1 or equivalent is available, create a Conditional Access policy scoped only to the lab group and a test application, requiring MFA. Start report-only; inspect sign-in results before enabling in the isolated tenant.
5. Sign in to the test app; review authentication details in sign-in logs.
Expected: MFA registration and applicable policy evaluation. Registration alone does not enforce MFA. Existing sessions may satisfy MFA without a new prompt. Cleanup: remove the lab policy and restore changed method settings.

## Lab 4 — Passwordless
1. Inspect Passkey (FIDO2) authentication method policy; target only the lab group if supported and authorized.
2. Register a supported passkey at Security info using the test user.
3. Test sign-in in a separate session; inspect authentication details.
Expected: supported passwordless sign-in succeeds. If unavailable, record blocked rather than bypass controls. Cleanup: remove test credential and restore policy settings.

## Lab 5 — Azure RBAC
1. In https://portal.azure.com select the test subscription; create an empty resource group rg-identity-lab.
2. Resource group > Access control (IAM) > Add role assignment > Reader.
3. Assign to lab-azure-readers; requires role assignment permission.
4. Sign in as test user and verify resource group visibility; verify resource creation is denied using an attempted non-billable management action, or inspect effective access.
Expected: read access only, assuming no other inherited grants. Allow propagation and refresh token. Cleanup: remove assignment and delete the empty lab resource group.

## Lab 6 — Audit and sign-in logs
1. Entra ID > Monitoring & health > Sign-in logs; filter by test user.
2. Inspect status, authentication details and Conditional Access results where available.
3. Open Audit logs and find group/user changes.
Expected: relevant events appear subject to retention, permissions and ingestion delay. Redact IDs, IPs and personal data before recording evidence.

## Optional design exercise — Domain Services
Draw a dedicated virtual network/subnet, managed domain and legacy application using domain DNS. Explain synchronization and domain join. No deployment required; managed domain services incur charges.

## Completion
Record results in lab-validation.md. Do not mark a lab passed until executed and verified.
