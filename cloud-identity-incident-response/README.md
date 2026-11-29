# Cloud Identity Security Upgrade & Incident Response Program

**Northstar Retail | Simulated Company Lab | 2026**

I used Microsoft Entra ID to investigate a simulated identity incident, contain and recover a test account, and validate the scope of a report-only Conditional Access policy.

## Incident timeline

Times are local as displayed in Entra on November 28, 2026.

| Time | Event | Evidence |
|---|---|---|
| 10:25:57 PM | Baseline sign-in succeeded | Timestamp recorded during the lab |
| 10:32:13 PM | Disabled the test account | [Audit log](evidence/06-containment-audit-log.png) |
| 10:33:36 PM | Revoked sign-in sessions | [Portal confirmation](evidence/03-sessions-revoked.png), [audit log](evidence/06-containment-audit-log.png) |
| 10:34:15 PM | Follow-up sign-in blocked with error 50057, account disabled | [Sign-in log](evidence/05-blocked-sign-in-log.png) |
| 11:38:10 PM | Sign-in succeeded after re-enablement and satisfied MFA | [Account re-enabled](evidence/11-account-reenabled.png), [recovery sign-in](evidence/12-recovery-sign-in-log.png) |

The blocked attempt was recorded **2 minutes 2 seconds after account disablement**. This measures the interval between the logged events for this exercise.

## Conditional Access validation

I configured an [Office 365 policy](evidence/07-report-only-policy.png) with a **Block access** grant control in **Report-only** mode. Both **What If** runs used SharePoint Online, Windows, and Browser.

| Test user | Result |
|---|---|
| Sara Test, in scope | [Policy matched and showed Block access as the configured grant control](evidence/08-what-if-in-scope.png) |
| Alex Morgan, comparison user | [Policy did not apply because of Users and groups scope](evidence/10-what-if-out-of-scope.png) |

Conditional Access stayed in **Report-only** mode. The verified sign-in block during containment came from disabling the test account.

## Response checklist

1. Confirm the test identity and record the baseline sign-in event.
2. Disable the test account and revoke its sessions.
3. Attempt a fresh sign-in and record the failure reason in Entra.
4. Re-enable the account and verify a successful fresh sign-in.
5. Save redacted evidence and document each action for handoff.
