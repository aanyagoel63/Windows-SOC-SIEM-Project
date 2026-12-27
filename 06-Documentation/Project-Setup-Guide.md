# Project Setup Guide

## Environment
Windows 11, Windows Event Viewer, Kali Linux (WSL), Elasticsearch, Logstash and Kibana. The lab used Elastic 8.19.27 as shown in Kibana saved objects.

## Reproduction checklist
1. Install compatible Elasticsearch, Logstash and Kibana versions in an authorized lab. Follow the official Elastic installation documentation: https://www.elastic.co/docs/deploy-manage/deploy/self-managed
2. Enable TLS and configure Kibana access. Create a restricted Elasticsearch ingestion API key and supply it through the Logstash keystore using the variable `es_api_key`. Never commit the key.
3. Export authorized Windows Security events and convert them to JSONL with `event_time`, `event_id` and relevant event fields. Use sanitized or synthetic samples for sharing.
4. Review `security-pipeline.example.conf` in the configuration folder. Adapt the input path and certificate path to your environment. The observed pipeline reads JSONL, parses `dd-MM-yyyy HH:mm:ss` in Asia/Kolkata, converts event IDs to integers and writes to `windows-security-logs` over HTTPS.
5. Place input files in the configured directory with appropriate Logstash read permissions. Validate the pipeline before starting it. Preserve sincedb to avoid unintended reprocessing.
6. Verify ingestion using the Elasticsearch count API with TLS verification and authorized credentials.
7. In Kibana, create the Windows Security Logs data view for `windows-security-logs` using `@timestamp`. Import the dashboard saved objects and detection rules from the project exports, after checking compatibility and references.
8. Use a time range covering the test data. Validate the rules using fresh synthetic Event ID 4625 records in the authorized lab.

## Verification
The original lab indexed 34,332 records before testing and 34,338 afterward. These are historical results, not guaranteed reproduction counts. Two custom rules produced eight alerts in the observed test.

## Scope
This is a reconstruction checklist, not a fully automated installation script. Exact installation commands and permissions depend on the target system. Do not publish raw Windows logs, credentials, private certificates or unsanitized exports.
