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

## Lab screenshots

### 1. Test account enabled before containment

![Test account enabled before containment](evidence/01-account-enabled.png)

### 2. Test account disabled

![Test account disabled](evidence/02-account-disabled.png)

### 3. Entra confirmation that sign-in sessions were revoked

![Entra confirmation that sign-in sessions were revoked](evidence/03-sessions-revoked.png)

### 4. Browser message after the blocked sign-in

![Browser message after the blocked sign-in](evidence/04-blocked-sign-in-browser.png)

### 5. Entra sign-in failure with error 50057

![Entra sign-in failure with error 50057](evidence/05-blocked-sign-in-log.png)

### 6. Audit log for account disablement and session revocation

![Audit log for account disablement and session revocation](evidence/06-containment-audit-log.png)

### 7. Office 365 Conditional Access policy in Report-only mode

![Office 365 Conditional Access policy in Report-only mode](evidence/07-report-only-policy.png)

### 8. What If result for the in-scope test user

![What If result for the in-scope test user](evidence/08-what-if-in-scope.png)

### 9. What If result showing zero applicable policies for the comparison user

![What If result showing zero applicable policies for the comparison user](evidence/09-what-if-no-applicable-policy.png)

### 10. What If result showing the comparison user was outside the Users and groups scope

![What If result showing the comparison user was outside the Users and groups scope](evidence/10-what-if-out-of-scope.png)

### 11. Test account re-enabled for recovery

![Test account re-enabled for recovery](evidence/11-account-reenabled.png)

### 12. Successful recovery sign-in with MFA satisfied

![Successful recovery sign-in with MFA satisfied](evidence/12-recovery-sign-in-log.png)

## Continue to Phase 2

[Splunk detection and triage](../phase-2-soc-detection/README.md) uses Windows Security logs to practice identifying and investigating suspicious activity.
