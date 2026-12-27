
# Windows Security Monitoring & Threat Detection Using ELK SIEM

## Project Overview

This project demonstrates the implementation of a Security Operations Center (SOC) lab for Windows security monitoring, threat detection, alert triage and incident investigation using the ELK Stack and Elastic Security SIEM.

The project combines Windows security logs with controlled synthetic authentication events to validate security detection rules in an authorized personal lab environment.

## Project Objectives

- Collect and process Windows security event logs.
- Centralize security data using Elasticsearch.
- Develop an interactive SOC monitoring dashboard.
- Implement custom SIEM detection rules.
- Detect failed authentication and potential brute-force activity.
- Perform alert triage and incident investigation.
- Map detection logic to the MITRE ATT&CK framework.
- Document investigation findings and case closure.

## Technology Stack

| Technology | Purpose |
|---|---|
| Windows 11 | Security event source |
| Windows Event Viewer | Security log collection |
| Kali Linux (WSL) | SIEM lab environment |
| Elasticsearch | Security log indexing and searching |
| Logstash | Log ingestion and processing |
| Kibana | Data visualization and monitoring |
| Elastic Security | Detection and incident investigation |
| KQL | Security event filtering |
| JSON / JSONL | Structured security data |
| MITRE ATT&CK | Threat classification |

## System Architecture

Windows Event Viewer
        |
        v
Security Log Collection and Preprocessing
        |
        v
Logstash Pipeline
        |
        v
Elasticsearch
        |
        v
Kibana SOC Dashboard
        |
        v
Elastic SIEM Detection Rules
        |
        v
Security Alerts
        |
        v
Alert Triage and Investigation
        |
        v
Case Management and Documentation

## Windows Security Events Monitored

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4672 | Special privileges assigned to new logon |
| 4720 | User account creation |
| 4740 | User account lockout |
| 1102 | Security audit log cleared |

## Detection Rules

### Rule 1: Windows Failed Login Detection

- Rule type: Custom query
- Event ID: 4625
- Severity: Medium
- Risk score: 47
- Query: `event_id: 4625`
- Execution interval: 5 minutes

This rule identifies failed Windows authentication events for further SOC investigation.

### Rule 2: Windows Potential Brute Force Detection

- Rule type: Threshold
- Event ID: 4625
- Threshold: Five or more failed authentication events
- Grouping: host.name.keyword
- Severity: High
- Risk score: 73
- Execution interval: 5 minutes
- Detection lookback: 6 minutes

This rule identifies repeated authentication failures associated with the same host within the configured detection window.

## Verified Project Results

| Metric | Result |
|---|---:|
| Initial indexed security records | 34,332 |
| Additional synthetic test records | 6 |
| Final indexed records | 34,338 |
| Custom detection rules | 2 |
| Total generated alerts | 8 |
| Medium-severity alerts | 6 |
| High-severity alerts | 2 |

Alert counts represent detection outputs and do not necessarily represent distinct security incidents.

## MITRE ATT&CK Mapping

| Attribute | Mapping |
|---|---|
| Tactic | Credential Access |
| Tactic ID | TA0006 |
| Technique | Brute Force |
| Technique ID | T1110 |

## Incident Investigation

A high-severity potential brute-force alert was investigated using Elastic Security.

The investigation included:

- Alert severity and risk score analysis
- Detection threshold verification
- Security event analysis
- MITRE ATT&CK mapping
- Investigation notes
- SOC case creation
- Incident classification
- Case closure

The selected threshold alert identified five synthetic failed authentication events associated with the same host.

## Incident Classification

True positive for detection logic validation in a controlled laboratory simulation.

The authentication test events were intentionally generated for educational purposes. No genuine malicious attack or successful compromise was established.

## Security Measures

- HTTPS communication with Elasticsearch
- TLS certificate verification
- API key-based authentication
- Externalized API key reference in Logstash configuration
- Authorized personal laboratory environment

## Project Deliverables

- Windows security monitoring dashboard
- Logstash example pipeline configuration
- Exported SIEM detection rules
- Exported Kibana saved objects
- Synthetic authentication test data
- Investigation screenshots
- Professional incident investigation report

## Skills Demonstrated

- Security Information and Event Management (SIEM)
- Windows security log analysis
- ELK Stack configuration
- Security data ingestion
- Kibana dashboard development
- Detection engineering
- KQL query development
- Alert triage
- Incident investigation
- MITRE ATT&CK mapping
- SOC case management
- Technical documentation

## Limitations

- The project uses a single-host laboratory environment.
- Brute-force detection was validated using synthetic events.
- Repeated failed authentication does not independently prove malicious intent.
- Production-scale performance and detection accuracy have not been evaluated.
- Continuous enterprise endpoint monitoring and automated containment are outside the current scope.

## Future Enhancements

- Real-time endpoint log collection using Elastic Agent or Winlogbeat
- Multi-host security monitoring
- Additional detection rules
- Threat intelligence integration
- Alert correlation and false-positive reduction
- Automated incident response workflows

## Ethical Disclaimer

This project was conducted exclusively in an authorized personal cybersecurity lab for educational and defensive security purposes.

No unauthorized systems were targeted.

## Author

Aanya Goel

B.Tech Computer Science and Engineering

Cybersecurity | SOC | SIEM | Threat Detection

GitHub: https://github.com/aanyagoel63
