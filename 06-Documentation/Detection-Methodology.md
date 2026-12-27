# Detection Methodology

## Detection logic
| Rule | Query | Type | Severity | Risk score |
|---|---|---|---|---|
| Windows Failed Login Detection | `event_id: 4625` | Custom query | Medium | 47 |
| Windows Potential Brute Force Detection | `event_id: 4625` | Threshold | High | 73 |

Both rules run every five minutes. The threshold rule groups by `host.name.keyword` and triggers at five or more matching events within its six-minute lookback. The exported failed-login rule uses a 125-minute lookback. Review overlapping windows and duplicate alerts during tuning.

## Investigation workflow
1. Review alert severity, timestamp, rule and risk score.
2. Inspect threshold evidence and underlying authentication events; correlate host, account and source address where available.
3. Compare against known authorized tests and normal authentication activity.
4. Map potential brute-force behavior to MITRE ATT&CK Credential Access (TA0006), Brute Force (T1110).
5. Record evidence, classification and limitations in a case; close the case after documenting the outcome.

## Verified outcome
Six medium and two high alerts were observed. One selected high alert was attached to the closed brute-force investigation case. Its threshold evidence showed five synthetic failed authentication events. This is a true positive for detection logic validation, not confirmation of a malicious attack or compromise. Alert counts are not unique incident counts.

## Recommendations and limitations
Correlate failures with successful logons, account identity and source information. Tune thresholds against legitimate failures and overlapping rule windows. In production, follow approved containment procedures only after investigation. No production containment or enterprise detection accuracy was established in this lab.

Reference: https://attack.mitre.org/techniques/T1110/
