# Operation Shadow Identity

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

![Detection validation](Evidence/09_detection_match.png)

[Closed incident evidence](Evidence/10_closed_incident.png) · [All curated evidence](Evidence/)

## Limitations
The original 30-account investigation and the 10-account validation incident are separate. Four controlled scenarios do not establish production precision or recall. Overlapping windows can repeat alerts; distributed or slow spraying and shared egress IPs require further testing. No production containment was performed. Evidence is curated and redacted; no raw credentials or ingestion secrets are included.
