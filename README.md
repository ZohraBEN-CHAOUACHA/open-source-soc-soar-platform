# Open-Source SOC/SOAR Platform

Containerized Security Operations Center with automated incident response (SOAR) and machine-learning alert scoring, designed and validated in a VMware lab as a final-year engineering project.

![Architecture](01-architecture.png)

## What it does
Detects attacks, enriches them with threat intelligence, scores their severity with machine learning, opens an incident case, blocks the attacker and notifies the analyst, automatically.

```mermaid
flowchart LR
  A[Agents · OPNsense + Suricata<br>Cowrie honeypot] --> B[Wazuh SIEM]
  B -->|webhook| C[n8n router]
  C --> D[Specialized workflow]
  D --> E[Cortex enrichment<br>MISP · AbuseIPDB]
  D --> F[ML scoring API]
  D --> G[TheHive case]
  D --> H[IP block + e-mail]
```

## Stack
Wazuh · Suricata · OPNsense · Cowrie · TheHive · Cortex · MISP · n8n · Grafana · Prometheus · HashiCorp Vault · Nginx (TLS 1.3) · Docker Compose · FastAPI · scikit-learn

## Key features
- **18 containers** in an isolated Docker network
- **Detection** mapped to MITRE ATT&CK: SSH brute force (T1110), DoS/DDoS (T1499), port scan (T1595), honeypot intrusions
- **n8n workflows:** central router, honeypot, brute force, DoS/DDoS, web attack, critical report (every 4 h) and weekly report
- **ML alert scoring:** Random Forest trained on CICIDS 2017 combined with real Wazuh logs, served through a FastAPI service
- **Hardening:** private PKI (RSA-4096), TLS 1.3 reverse proxy, iptables policy, secrets centralized in HashiCorp Vault
- **Maturity tracking** against SOC-CMM and NIST CSF 2.0

## Results (lab environment)
| Step | Measured time |
|---|---|
| Detection of a SYN flood (Suricata) | < 15 s |
| Case creation in TheHive | < 5 s |
| Enrichment with Cortex | 20–30 s |
| ML scoring | < 1 s |
| IP block on OPNsense | < 5 s |
| **Full pipeline (SSH brute force)** | **47 s on average** |

## Screenshots

**Running containers** (excerpt)

![Containers](02-containers.png)

**n8n workflows**

![n8n workflows](03-n8n-workflows.png)

**Automatic case created in TheHive**

![TheHive case](04-thehive-case.png)

**Attacker IP blocked on OPNsense**

![OPNsense block](05-opnsense-block.png)

**SOC KPI dashboard** (Grafana). Dashboard MTTR: 45 s; average full pipeline: 47 s.

![KPI dashboard](06-kpi-dashboard.png)

## Tests performed
Four attack scenarios were run from a Kali Linux machine against the lab: SSH brute force, SYN flood, Nmap port scan, and honeypot intrusion. Each one triggered the full automated pipeline.

> Configuration files and workflows are not published in this repository. Feel free to contact me for details.

## Author
Zohra Ben Chaouacha · [LinkedIn](https://linkedin.com/in/zohra-ben-chaouacha)
