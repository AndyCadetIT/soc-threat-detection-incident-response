# SOC Threat Detection & Incident Response

## Project Overview

I built and operated a simulated Security Operations Center (SOC) using Wazuh, Ubuntu Server and Windows 11. The project focused on detecting security events, investigating alerts, verifying findings against original logs and performing incident remediation.

## Lab Environment

- macOS and UTM virtualization
- Ubuntu Server
- Wazuh Manager, Indexer, Dashboard and Agent
- Windows 11 ARM
- PowerShell, SSH, UFW and Netplan

## Incident Investigations

| Incident | Investigation | Outcome |
|---|---|---|
| SOC-INC-001 | Failed authentication | Verified isolated login failure through Windows Security logs |
| SOC-INC-002 | File integrity monitoring | Recovered deleted file and verified original SHA-256 hash |
| SOC-INC-003 | Administrative privilege assignment | Removed privileges, deleted test account and verified original baseline |

## Key Results

- Deployed a working Wazuh SIEM environment with an integrated Windows endpoint.
- Detected all nine controlled security events across three investigations.
- Correlated Wazuh alerts with Windows event records, account SIDs and file hashes.
- Verified restricted dashboard and API access from the management host over IPv4.
- Identified and documented an unresolved SIEM timestamp discrepancy.
- Documented 75 screenshot evidence entries and three incident investigation records.

## Technical Report

[Download Full Technical Project Report (PDF)](https://github.com/AndyCadetIT/soc-threat-detection-incident-response/releases/download/v1.0/SOC-Threat-Detection-Incident-Response-Rewiew.pdf)

## Scope

All activities were performed in a controlled virtual lab. This project represents hands-on independent learning, not production SOC employment experience.

**Author:** Andy Cadet
