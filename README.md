# Open-Source SOC/SOAR Platform

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat)
![Status](https://img.shields.io/badge/environment-VMware_lab-lightgrey?style=flat)

A containerized Security Operations Center with automated incident response (SOAR) and machine-learning alert scoring. Designed, built, secured and validated in a VMware lab as my final-year engineering project (2025–2026).

![Architecture](01-architecture.png)

## Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Automated response pipeline](#automated-response-pipeline)
- [Stack](#stack)
- [Security hardening](#security-hardening)
- [Machine-learning alert scoring](#machine-learning-alert-scoring)
- [MITRE ATT&CK coverage](#mitre-attck-coverage)
- [Attack scenarios and results](#attack-scenarios-and-results)
- [Screenshots](#screenshots)
- [Project method](#project-method)
- [Skills demonstrated](#skills-demonstrated)
- [Limitations](#limitations)
- [Repository status](#repository-status)

## Overview
Small and mid-size teams often have logs but no time to triage them. This project shows how a full detection-and-response chain can be built with open-source tools:

1. **Collect** events from endpoints, a firewall/IDS and a honeypot.
2. **Detect and correlate** them in a SIEM, with automatic MITRE ATT&CK mapping.
3. **Orchestrate** the response with workflows triggered by webhook.
4. **Enrich** indicators with threat intelligence and **score** severity with machine learning.
5. **Respond**: open an incident case, block the attacker's IP, notify the analyst.
6. **Report**: dashboards, plus periodic PDF reports sent by e-mail.

## Architecture
The lab runs on a single VMware Workstation host with three virtual machines:

| VM | Role |
|---|---|
| **Kali Linux** | Attacker machine, also running a Wazuh agent |
| **OPNsense** | Firewall and NAT, with the Suricata IDS and remote syslog to the SIEM |
| **Ubuntu Server** | SOC server hosting **18 Docker containers** in an isolated network |

```mermaid
flowchart LR
  K[Kali Linux<br>attacker] -->|attacks| O[OPNsense<br>firewall + Suricata IDS]
  O --> U[Ubuntu Server<br>SOC · 18 containers]
  O -.->|syslog| U
  U -.->|block IP via API| O
```

The platform is organized into seven functional blocks:

| Block | Components | Role |
|---|---|---|
| Security and access | Nginx, HashiCorp Vault, Docker network, iptables | Single HTTPS entry point, secret storage, network isolation |
| SIEM | Wazuh (manager, indexer, dashboard) | Collection, correlation, alert indexing, webhook triggers |
| Threat intelligence | MISP, Cowrie honeypot | IOC sharing (CIRCL, Feodo Tracker, OpenPhish, Tor nodes), attack capture on SSH/Telnet |
| SOAR | n8n | Orchestrates the whole response pipeline |
| Incident management | TheHive, Cortex | Case handling, automated observable analysis |
| AI scoring | Random Forest model behind an API | Severity prediction for each alert |
| Visualization and reporting | Grafana, Prometheus, cAdvisor, node-exporter | Real-time SOC KPIs, e-mail reports |

## Automated response pipeline
```mermaid
flowchart LR
  A[Agents · OPNsense + Suricata<br>Cowrie honeypot] --> B[Wazuh SIEM]
  B -->|webhook| C[n8n router]
  C --> D[Attack-specific workflow]
  D --> E[Cortex enrichment<br>AbuseIPDB · VirusTotal · GeoIP · MISP]
  D --> F[ML scoring API]
  D --> G[TheHive case<br>with MITRE tags]
  D --> H[IP block on OPNsense]
  D --> I[E-mail to analyst]
```

**Workflows in n8n**

| Workflow | Trigger | Purpose |
|---|---|---|
| Router (central) | Wazuh master webhook | Dispatches each alert to the right workflow |
| Honeypot (Cowrie) | Webhook | Handles intrusion attempts captured by the honeypot |
| Brute force | Webhook | SSH and authentication attacks |
| DoS/DDoS | Webhook | Denial-of-service attacks |
| Web attack | Webhook | SQL injection, XSS, web scans |
| Critical report | Every 4 hours | PDF report of critical incidents |
| Weekly report | Monday 08:00 | PDF summary of medium-severity incidents |

For each alert, the pipeline normalizes the data, creates the TheHive case, enriches the source IP, computes an ML severity score, blocks the attacker when relevant, updates the case and sends an e-mail notification.

## Stack
| Category | Tools |
|---|---|
| SIEM / IDS | Wazuh, OpenSearch, Suricata (ET Open and abuse.ch rule sets) |
| Firewall | OPNsense |
| Incident response | TheHive 5, Cortex (AbuseIPDB, VirusTotal, MaxMind GeoIP, MISP analyzers) |
| Threat intelligence | MISP, Cowrie honeypot |
| Automation | n8n |
| Machine learning | Python, scikit-learn, FastAPI |
| Monitoring | Grafana, Prometheus, cAdvisor, node-exporter |
| Security | Nginx (TLS 1.3), HashiCorp Vault, private PKI, iptables |
| Infrastructure | Docker Compose, Ubuntu Server, VMware Workstation, Kali Linux |

## Security hardening
The platform was first deployed functionally, then secured in a dedicated sprint. Measured improvements:

| Dimension | Before | After |
|---|---|---|
| Transport | HTTP, clear text | HTTPS with TLS 1.3 behind a reverse proxy |
| Certificates | Self-signed, browser warnings | Private CA (RSA-4096), valid trust chain |
| Secrets | API keys stored in clear text in workflows | Centralized in Vault, encrypted at rest (AES-256-GCM), access logged |
| Exposed ports | All services reachable directly | Removed or blocked with an iptables DOCKER-USER policy |
| Alert enrichment | Manual | Automatic through Cortex |

## Machine-learning alert scoring
- **Model:** Random Forest (200 trees, max depth 15, balanced class weights).
- **Training data:** a combined dataset of 15,145 samples built from three sources: the public CICIDS 2017 dataset, real Wazuh/Suricata alerts from the lab, and TheHive cases.
- **Inputs (4 features):** rule level, rule ID, hour of day, attack type.
- **Output:** a severity class (HIGH, MEDIUM, LOW, NORMAL) with a confidence score, used to prioritize the TheHive case and decide on blocking.
- **Serving:** exposed as an internal HTTP API called by the n8n workflows; response time under one second.

The lab Wazuh instance indexed more than **318,000 alerts**, which fed the training data.

## MITRE ATT&CK coverage
| Tactic | Technique | Detected by |
|---|---|---|
| Reconnaissance | T1595 Active Scanning | Suricata scan rules |
| Initial Access | T1190 Exploit Public-Facing Application | Suricata web rules |
| Initial Access | T1078 Valid Accounts | Cowrie honeypot |
| Credential Access | T1110 Brute Force, T1110.001 Password Guessing | Wazuh, Cowrie |
| Execution | T1059 Command and Scripting Interpreter | Cowrie |
| Command and Control | T1105 Ingress Tool Transfer, T1071.004 DNS | Cowrie, Suricata DNS rules |
| Impact | T1498 Network DoS, T1499 Endpoint DoS | Suricata, Wazuh |

## Attack scenarios and results
Four attack scenarios were run from the Kali machine against the lab, each triggering the complete automated pipeline.

| Scenario | Attack tool | What happened |
|---|---|---|
| SSH brute force | Hydra | Wazuh alert, MITRE T1110 tag, HIGH-severity case in TheHive, IP blocked on OPNsense, e-mail sent |
| SYN flood (DoS) | hping3 | Detected by Suricata and forwarded to Wazuh, Cortex enrichment, case created, IP blocked |
| Port scan | Nmap | T1595 Active Scanning detected, case created with MITRE tactic and technique |
| Honeypot intrusion | SSH on the Cowrie honeypot | Session captured, honeypot workflow triggered, case created automatically |

**Measured pipeline timings (lab)**

| Step | Time |
|---|---|
| Suricata detection (SYN flood) | < 15 s |
| n8n webhook reception | < 2 s |
| TheHive case creation | < 5 s |
| Cortex enrichment | 20–30 s |
| ML scoring | < 1 s |
| IP block on OPNsense | < 5 s |
| E-mail notification | < 10 s |
| **Full pipeline (SSH brute force)** | **47 s on average** |

The Grafana dashboard reports a mean time to respond (MTTR) of 45 s and an automation rate of 95 %.

## Screenshots

**Running containers** (excerpt)

![Containers](02-containers.png)

**n8n workflows**

![n8n workflows](03-n8n-workflows.png)

**Automatic case created in TheHive** (with MITRE tags and the automated response)

![TheHive case](04-thehive-case.png)

**Attacker IP blocked on OPNsense** (blocklist alias)

![OPNsense block](05-opnsense-block.png)

**SOC KPI dashboard** (Grafana)

![KPI dashboard](06-kpi-dashboard.png)

## Project method
The project followed **Scrum** with four one-month sprints:

| Sprint | Goal | Deliverables |
|---|---|---|
| 1 | Base infrastructure | Wazuh, OPNsense, TheHive, MISP, Cortex running in containers |
| 2 | Security hardening | Nginx TLS 1.3, private CA, HashiCorp Vault |
| 3 | AI and SOAR | n8n workflows, Random Forest model, scoring API |
| 4 | Validation and reporting | Attack simulations from Kali, automatic PDF reports |

Progress was tracked against the **SOC-CMM** maturity model and the **NIST CSF 2.0** functions at the end of each sprint (self-assessed).

## Skills demonstrated
SIEM operation and rule correlation · incident response and case management · SOAR workflow design · threat intelligence enrichment · network security (firewall, IDS, honeypot) · infrastructure hardening (PKI, TLS, secrets management) · applied machine learning · Docker-based deployment · security testing · technical documentation.

## Limitations
- Everything was built and tested in an **isolated lab** with simulated attacks, not in production.
- The ML model is a proof of concept: it uses only four features and a controlled dataset, so its very high lab accuracy should not be read as real-world performance.
- Detection coverage is limited to the four scenarios above and the MITRE techniques listed.

## Repository status
This repository documents the architecture, results and screenshots of the project. Configuration files, workflows and code are **not published** here because they contain environment-specific settings. Feel free to contact me for details or a walkthrough.

## Author
**Zohra Ben Chaouacha**, computer engineer (cybersecurity), Sousse, Tunisia
[LinkedIn](https://linkedin.com/in/zohra-ben-chaouacha) · [GitHub profile](https://github.com/ZohraBEN-CHAOUACHA)
