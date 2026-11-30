# Northstar Retail SOC Lab — Splunk Detection and Triage

**Simulated Company Lab | Phase 2 | 2026**

[Read Phase 1 — Entra ID incident response](../cloud-identity-incident-response/README.md)

## Scope

I used Splunk Enterprise and Windows Security logs from one lab computer to test detections for failed logons, new local accounts, and local Administrators group changes.

## Approach

I wrote three SPL searches and compared the results against known lab activity. I tested repeated failed logons in equal five-minute windows and ran the account-creation search over a window with unrelated sign-in activity. For the Administrators filter, I used observed Windows logs and a separate synthetic test.

![Windows Security events searchable in Splunk Enterprise](evidence/00-windows-security-log-ingestion.png)

The initial ingestion check displayed ten Windows Security events. The search used `head 10` to limit the displayed results.

## Evidence

### Detection 1 — Repeated failed logons (4625)

[Lab SPL](detections/01-repeated-failed-logons.spl)

The search extracts the target account from the failed-logon section, then counts events by host and target account. The lab threshold is two failures in the selected five-minute window. The time picker supplies that window, and the query is scoped to the test account.

| Local time, November 29, 2026 | Events | Detection rows |
|---|---:|---:|
| 7:40–7:45 PM | 1 | 0 |
| 7:47–7:52 PM | 2 | 1 |

![Single failure below threshold](evidence/01-failed-logon-below-threshold.png)

![Two failures meet the threshold](evidence/02-failed-logon-threshold-match.png)

![Timeline of the two failed logons](evidence/03-failed-logon-timeline.png)

### Detection 2 — New local account (4720)

[Lab SPL](detections/02-account-creation.spl)

The search captured the approved creation of SOC-Test at 7:36:33.516 PM local time on November 29. It extracts the creator and newly created account into separate fields. The same search returned zero rows for 7:47–7:52 PM, a window that contained the test logon failures. Expected provisioning is one reason a match may be benign.

![Account creation match](evidence/04-account-creation-match.png)

![Account creation comparison returned zero rows](evidence/05-account-creation-comparison.png)

### Detection 3 — Local Administrators group addition (4732)

[Lab SPL](detections/03-administrators-membership.spl) · [Synthetic filter test](detections/03-synthetic-test.spl)

Three observed group additions involved Event Log Readers, Performance Monitor Users, and Users. The Administrators filter returned zero on the observed logs. In a separate two-row synthetic test, the filter returned the Administrators row and excluded the Users row. The synthetic test covers the filter logic. Live Administrators-event ingestion and field extraction still need positive validation. An approved administrator assignment is one reason a match may be benign.

![Group additions observed in Windows logs](evidence/06-observed-group-additions.png)

![No live Administrators matches](evidence/07-administrators-no-live-match.png)

![Synthetic Administrators match](evidence/08-administrators-synthetic-match.png)

## Actions

I reviewed two interactive failed logons for the same test account and host at 7:49:36.565 PM and 7:49:41.195 PM local time. The events were 4.630 seconds apart and matched my controlled attempts, so I closed the simulated case as expected lab activity. For an unexplained match, I would verify the source and look for a successful sign-in after the failures before deciding whether to escalate.

## Limitations

The searches were run interactively. Scheduled alerts and notifications were outside the test scope. The Administrators positive case verified filter logic with synthetic data. A live positive event is still needed to validate ingestion and field extraction for an Administrators addition. Phase 1 and Phase 2 are separate exercises within the same fictional company scenario.
