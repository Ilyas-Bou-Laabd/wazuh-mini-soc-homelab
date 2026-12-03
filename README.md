# 🛡️ Mini SOC Home Lab — Wazuh SIEM + Kali Linux Endpoint

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh_4.14.10-blue)
![Docker](https://img.shields.io/badge/Deployed_with-Docker_Compose-2496ED)
![WSL2](https://img.shields.io/badge/Host-WSL_2-orange)
![Kali](https://img.shields.io/badge/Endpoint-Kali_Linux-557C94)
![MITRE](https://img.shields.io/badge/Mapped_to-MITRE_ATT%26CK-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> A fully virtualized, resource-optimized **Security Operations Center (SOC)** lab: collect endpoint telemetry, simulate attacks, detect them in a SIEM, and map the alerts to **MITRE ATT&CK** — all on an 8 GB RAM laptop.

📖 **Want to build it yourself? Follow the step-by-step guide (with troubleshooting):**
👉 **https://Ilyas-Bou-Laabd.github.io/wazuh-mini-soc-homelab/**

---

## 📌 Table of Contents
1. [Project Goals](#-project-goals)
2. [Architecture](#architecture)
3. [Tech Stack](#-tech-stack)
4. [How to Build It](#how-to-build-it)
5. [Attack Simulations & Detections](#-attack-simulations--detections)
6. [Results & Screenshots](#-results--screenshots)
7. [Security Findings](#-security-findings)
8. [Troubleshooting (Real Issues I Solved)](#-troubleshooting-real-issues-i-solved)
9. [Skills Demonstrated](#-skills-demonstrated)
10. [Future Improvements](#-future-improvements)

---

## 🎯 Project Goals
- Build a private **blue-team** environment instead of only running standalone scans.
- Deploy a complete SIEM stack (**manager, indexer, dashboard**) with Docker on **WSL 2**.
- Enroll a Linux endpoint and ship its logs to the SIEM in real time.
- Generate **realistic security events** (SSH brute force, valid logins) and investigate them as a SOC analyst would.
- Map detections to **MITRE ATT&CK** and review **compliance, vulnerability and configuration** posture.
- Document everything, including the failures, so the lab is reproducible.

## Architecture

```mermaid
flowchart LR
    subgraph Host["Windows Host (8 GB RAM)"]
        subgraph WSL2["WSL 2 + Docker"]
            M["wazuh.manager"]
            I["wazuh.indexer"]
            D["wazuh.dashboard"]
            M --> I --> D
        end
    end
    subgraph VM["Kali Linux VM"]
        A["Wazuh Agent<br/>kali-endpoint-01"]
    end
    ATT["Simulated attacker<br/>SSH brute force"] -.-> A
    A -- "1514/tcp events<br/>1515/tcp enrollment" --> M
    Analyst(("SOC Analyst")) -- "https :443" --> D
```

| Component | Role | Details |
|---|---|---|
| `wazuh.manager` | Analysis engine, rules, agent management | Cluster node `node01` |
| `wazuh.indexer` | Stores and indexes alerts | OpenSearch-based, JVM heap limited to 1 GB |
| `wazuh.dashboard` | Visualization & threat hunting UI | Web interface |
| `kali-endpoint-01` | Monitored endpoint (Agent ID `001`) | Kali GNU/Linux 2026.3 · 4 cores · 1.9 GB RAM · IP `192.168.204.128` |

## 🧰 Tech Stack
- **SIEM / XDR:** Wazuh v4.14.10
- **Virtualization:** WSL 2, Docker, Docker Compose, VMware Workstation, Kali Linux VM
- **Frameworks:** MITRE ATT&CK, PCI DSS, CIS Benchmarks
- **Attack simulation:** SSH login attempts (failed & successful)

## How to Build It

The complete walkthrough lives in the **[step-by-step guide](https://Ilyas-Bou-Laabd.github.io/wazuh-mini-soc-homelab/)** (Windows/WSL 2 and native Linux). In short:

1. **Prepare the host** — cap WSL 2 memory (`.wslconfig`), free disk space *(Windows only)*.
2. **Deploy Wazuh** — clone the official `wazuh-docker` repo (`v4.14.10`), lower the indexer JVM heap to 1 GB, generate certificates, set `vm.max_map_count`, run `docker compose up -d`.
3. **Prepare Kali** — NAT network, get a DHCP address, confirm the host is reachable, open ports `1514/1515` on the host firewall.
4. **Enroll the agent** — install `wazuh-agent` on Kali pointing to the host IP, name it `kali-endpoint-01`.
5. **Generate telemetry** — failed/successful SSH logins, file changes, then investigate in the dashboard.

> 🔐 No credentials, certificates or private keys are stored in this repository. The lab uses the public Wazuh defaults and is isolated from the internet.

## 🔥 Attack Simulations & Detections

| # | Scenario | How it was generated | What Wazuh detected | MITRE ATT&CK |
|---|---|---|---|---|
| 1 | SSH brute force / password guessing | Repeated failed SSH logins against the Kali endpoint | **8 authentication failure alerts** (rule levels 5 and 10) | T1110 Brute Force · Password Guessing · SSH |
| 2 | Successful logins after failures | Valid SSH/system logins | **4 authentication success alerts** | T1078 Valid Accounts |
| 3 | Multi-tactic coverage | Combined activity above | Credential Access, Defense Evasion, Privilege Escalation, Initial Access, Lateral Movement | Top tactics on the agent dashboard |

> 🔎 Hunting tip: filter on `rule.level: 7 to 11` and the `Authentication failure` rule group in **Threat Hunting** to isolate brute-force attempts.

## 📸 Results & Screenshots

> [!NOTE]
> **About the screenshots:** the number shown next to "API" in the dashboard is only the name of the dashboard's API connection, not a password, token, or key. The IP address `192.168.204.128` belongs to a Kali Linux virtual machine on a private network inside my own computer (private ranges like `192.168.x.x` can't be reached from the internet). This is an isolated lab, so no sensitive data is exposed.
### Agent enrolled and active

![Agent active](screenshots/01-agent-active.png)

### Brute-force detection (8 authentication failures + MITRE mapping)
![Authentication failures](screenshots/02-auth-failures-mitre.png)

### Authentication successes (Valid Accounts)
![Authentication success](screenshots/03-auth-success.png)

### Full endpoint overview (inventory, MITRE, compliance, vulnerabilities, SCA)
![Agent overview](screenshots/04-agent-overview.png)

## 🔍 Security Findings

Beyond the simulated attacks, Wazuh assessed the endpoint itself:

| Area | Result |
|---|---|
| **Vulnerability Detection** | 0 Critical · **1 High** · **1 Medium** · 0 Low (affected package: `weasyprint`) |
| **Security Configuration Assessment** | CIS Distribution Independent Linux Benchmark v2.0.0 → 84 passed / 97 failed / 9 N/A → **46% score** |
| **Compliance view** | PCI DSS requirement mapping (e.g. 2.2, 10.2.5, 10.2.4) |
| **File Integrity Monitoring** | Enabled, no unexpected changes during the observation window |

**Analyst takeaway:** the 46% CIS score is expected for a default Kali install (a pentesting OS, not a hardened server). In production, the failed checks would be remediated and the High/Medium vulnerabilities patched.

## 🧯 Troubleshooting (Real Issues I Solved)

| Problem | Symptom | Root cause | Fix |
|---|---|---|---|
| Dashboard login rejected | "Not ready yet" / invalid credentials | Containers still initializing or holding stale state | Wait until all services are healthy, check `docker compose logs`, reset volumes if state is corrupted |
| Docker Desktop WSL engine crash | `/dev/sde` mount/format error, then `docker: Input/output error` | Corrupted WSL virtual disk | Reset the WSL/Docker distro and redeploy the stack |
| Almost no free disk (~80 MB) | Containers and virtual disk operations failing | Full host drive / bloated Docker data | Freed space, `docker system prune`, removed stale containers/volumes |
| Kali cannot reach the host | `ping` → `Network is unreachable` | No IP/route on the VM adapter | Set adapter to NAT + connected, bring `eth0` up, request DHCP, verify the default route |

More problems and detailed fixes are in the [guide's troubleshooting section](https://Ilyas-Bou-Laabd.github.io/wazuh-mini-soc-homelab/#trouble).

## 🧠 Skills Demonstrated
- SIEM deployment, tuning and administration (Wazuh)
- Containerization with Docker Compose on WSL 2 under tight hardware limits
- Linux endpoint monitoring and agent management
- Log analysis, alert triage and threat hunting (DQL filters)
- Mapping detections to **MITRE ATT&CK**
- Vulnerability management, CIS/SCA and PCI DSS compliance reading
- Network troubleshooting and systematic root-cause analysis
- Technical documentation (README + published guide)

## 🚀 Future Improvements
- [ ] Add a **Windows agent** and Sysmon for richer telemetry
- [ ] Trigger and document **File Integrity Monitoring** alerts
- [ ] Write **custom detection rules** and decoders
- [ ] Enable **Active Response** to auto-block brute-force IPs
- [ ] Integrate **VirusTotal** and a threat-intel feed
- [ ] Add alert notifications (email / Slack / Telegram)
- [ ] Simulate more techniques (privilege escalation, persistence) with Atomic Red Team

## 📂 Repository Content
```
.
├── README.md        # this file
├── index.html       # step-by-step guide (GitHub Pages)
├── screenshots/     # dashboard evidence
└── .gitignore
```

## ⚠️ Disclaimer
This lab runs in an isolated, private environment for **educational purposes only**. Never run attack simulations against systems you do not own or have permission to test.

---
⭐ If this project helped you, consider starring the repository!
