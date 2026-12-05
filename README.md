# Open-Source SOC/SOAR Platform

Containerized Security Operations Center with automated incident response (SOAR) and machine-learning alert scoring, built and validated in a VMware lab.

🇬🇧 English | [🇫🇷 Français](README.fr.md)

![Architecture](docs/screenshots/architecture.png)

## What it does
Detects attacks, enriches them with threat intelligence, scores their severity with ML, opens a case, blocks the attacker and notifies the analyst, automatically.

```mermaid
flowchart LR
  A[Kali / Windows agents<br>OPNsense + Suricata<br>Cowrie honeypot] --> B[Wazuh SIEM]
  B -->|webhook| C[n8n Router]
  C --> D[Specialized workflow]
  D --> E[Cortex enrichment<br>MISP · AbuseIPDB]
  D --> F[ML API<br>Random Forest]
  D --> G[TheHive case]
  D --> H[OPNsense IP block + email]
```

## Stack
Wazuh · Suricata · OPNsense · Cowrie · TheHive · Cortex · MISP · n8n · Grafana · Prometheus · cAdvisor · HashiCorp Vault · Nginx (TLS 1.3) · Docker Compose · FastAPI · scikit-learn

## Features
- **18 containers** in an isolated Docker network, deployed with Docker Compose
- **Detection** mapped to MITRE ATT&CK: brute force SSH (T1110), DoS/DDoS (T1499), port scan (T1595), honeypot intrusions
- **7 n8n workflows:** central router, honeypot, brute force, DoS/DDoS, web attack, critical report (every 4 h), weekly report
- **ML scoring:** Random Forest trained on CICIDS 2017 combined with real Wazuh logs, served through a FastAPI service
- **Hardening:** private PKI (RSA-4096), TLS 1.3 reverse proxy, iptables DOCKER-USER policy, secrets centralized in Vault (KV v2)
- **Maturity tracking** against SOC-CMM and NIST CSF 2.0

## Results (lab environment)
| Metric | Measured |
|---|---|
| Suricata detection (SYN flood) | < 15 s |
| Full SOAR pipeline (SSH brute force) | 47 s on average |
| ML scoring | < 1 s |
| Automatic actions | case creation, IP block, e-mail |

## Getting started
```bash
git clone https://github.com/ZohraBEN-CHAOUACHA/open-source-soc-soar-platform.git
cd open-source-soc-soar-platform
cp .env.example .env     # fill in your own values
docker compose -f docker/docker-compose.yml up -d
```
Import the workflows from `n8n-workflows/` into n8n and add your own credentials.

## Tests
Four scenarios were run from a Kali machine against the lab: SSH brute force (Hydra), SYN flood (hping3), Nmap scan, honeypot intrusion. See [`tests/scenarios.md`](tests/scenarios.md).

> ⚠️ For educational use in an isolated lab only. Never run these attacks against systems you do not own.

## Author
Zohra Ben Chaouacha · [LinkedIn](https://linkedin.com/in/zohra-ben-chaouacha)
