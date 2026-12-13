# Operation Shadow Identity

![Operation Shadow Identity portfolio cover](./operation-shadow-identity-thumbnail.png)

*Cover illustration. The lab verified detection; no production containment was performed.*

Independent cybersecurity lab | Microsoft Sentinel · KQL · Azure Monitor Logs · PowerShell

## Overview
Investigated a simulated password spray targeting 30 accounts from one source IP, assessed subsequent successful sign-ins, and deployed a custom scheduled analytics rule. No compromise was identified in the reviewed telemetry.

[Read the full investigation report (PDF)](Operation_Shadow_Identity_Portfolio.pdf)

## Architecture
Synthetic sign-in telemetry → Logs Ingestion API → ShadowSignInLogs_CL → KQL → Sentinel analytics → incident management.

## Detection engineering
- Five or more unique accounts with result code 50126 from one IP in 30 minutes; evaluated every five minutes.
- MITRE ATT&CK T1110.003; IP entity mapping, dynamic alert details and one-hour incident grouping.
- [Detection query](Evidence/Detection.kql)

## Controlled validation
| Scenario | Attempts / unique users | Expected | Observed |
|---|---:|---|---|
| Password spray | 10 / 10 | Match | Match |
| Below threshold | 4 / 4 | No match | No match |
| Single-account failures | 10 / 1 | No match | No match |
| Successful sign-ins | 10 / 9 | No match | No match |

34 synthetic events; four scenarios matched expectations at the observed checkpoint. One high-severity incident with two grouped alerts was documented and closed as a simulated true positive.

[Closed incident evidence](Evidence/10_closed_incident.png) · [All curated evidence](Evidence/)

## Illustrated walkthrough

### 1. Scope the original alert

I grouped the simulated sign-in failures by source and account. One source targeted 30 accounts, which made this a broader identity investigation rather than a single-user lockout.

![Initial Sentinel results for the simulated password spray](./Evidence/01_original_spray.png)

### 2. Check for a successful follow-on sign-in

I compared later successful sign-ins with the baseline and checked the relevant anomaly criteria. I did not find evidence of a successful compromise in the telemetry I reviewed.

![Successful sign-in baseline](./Evidence/02_success_baseline.png)

![Anomaly review in Sentinel](./Evidence/03_anomaly_filter.png)

### 3. Deploy the Sentinel detection

I wrote a scheduled KQL rule focused on distinct accounts and mapped the behavior to MITRE ATT&CK T1110.003. I configured entity mapping and grouping so repeated alerts could be investigated together.

![Deployed Sentinel analytics rule](./Evidence/06_deployed_rule.png)

![Sentinel incident grouping configuration](./Evidence/04_incident_grouping.png)

### 4. Validate the rule against lookalikes

I tested 34 synthetic events across four scenarios. The test spray matched; the below-threshold, single-account, and successful-sign-in scenarios did not. This was a separate test from the original 30-account investigation.

![Controlled validation matrix](./Evidence/08_test_matrix.png)

![Detection match in Sentinel](./Evidence/09_detection_match.png)

### 5. Document the incident for handoff

I documented the timeline, source, and accounts for escalation. Separately, I closed the controlled validation incident as a simulated true positive for the intended behavior, without claiming a successful compromise or production containment.

![Closed validation incident in Sentinel](./Evidence/10_closed_incident.png)

## Limitations
The original 30-account investigation and the 10-account validation incident are separate. Four controlled scenarios do not establish production precision or recall. Overlapping windows can repeat alerts; distributed or slow spraying and shared egress IPs require further testing. No production containment was performed. Evidence is curated and redacted; no raw credentials or ingestion secrets are included.
