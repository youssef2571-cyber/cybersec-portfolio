# 🛡️ Youssef Hadeg
 
**Cybersecurity Graduate · SOC Analyst (L1) / Blue Team / Detection**
 
📍Morocco · open to Rabat, Casablanca and surrounding areas, or remote.  |  🟢 Open to junior SOC / Blue Team positions
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-youssef--hadeg-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/youssef-hadeg-248a76247)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:youssefelhadeg2002@gmail.com)
 
![Wazuh](https://img.shields.io/badge/Wazuh-005571) ![Splunk](https://img.shields.io/badge/Splunk-000000?logo=splunk&logoColor=white) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red) ![Zero Trust](https://img.shields.io/badge/Zero%20Trust-1f2937) ![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?logo=cisco&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?logo=windows&logoColor=white)
 
---
 
## 👋 About
 
Licence in Applied Computer Science & Cybersecurity (Université Mohammed V, Rabat, July 2026). This repository holds **13 documented projects**, mostly lab builds on KVM/QEMU and Docker, focused on **detection, log investigation, infrastructure hardening and incident response**.
 
I am looking for a junior position as a SOC Analyst (L1) or in a Blue Team, where I can keep building on hands-on detection work: writing rules, investigating alerts with SIEM tools and documenting what I find.
 
| 🎯 Target roles | 🌍 Location |
|---|---|
| SOC Analyst L1 · Blue Team · Detection / Security Monitoring | Rabat, Casablanca and surrounding areas, or remote |
 
---
 
## 📊 Skills Snapshot
 
| Area | Tools and concepts |
|---|---|
| 🔎 **SOC & Detection** | Splunk (SPL searches, dashboards), Wazuh (custom XML rules, FIM, rootcheck), Sysmon, Windows event log investigation, MITRE ATT&CK, Cyber Kill Chain, IDS/IPS, honeynet, anomaly detection (Isolation Forest) |
| 🏰 **Infrastructure security** | Zero Trust (Teleport, RBAC, MFA WebAuthn), IPsec VPN, ACL, DHCP Snooping/DAI, Port Security, Root/BPDU Guard, PKI/AD CS |
| 🖥️ **Systems & virtualization** | RHEL 10.1, Windows Server 2022 (AD DS, GPO, DNS/DHCP, WSUS), KVM/QEMU, Docker Compose, GNS3 |
| 🌐 **Networking** | VLAN, STP, OSPF, EIGRP, Wireshark, SNMP, Nagios, Zabbix |
| ⚔️ **Offensive (to support defense)** | Kali Linux, Nmap, Hydra, sqlmap, Nikto, CVE correlation (NVD), OWASP Top 10 |
| 💻 **Programming** | Python, Bash, PowerShell, C/C++, Java, PHP, SQL |
 
---
 
## 🏅 Certifications
 
![CCNA](https://img.shields.io/badge/Cisco-CCNA-1BA0D7)
![Ethical Hacker](https://img.shields.io/badge/Cisco-Ethical%20Hacker-1BA0D7)
![Cyber Threat Management](https://img.shields.io/badge/Cisco-Cyber%20Threat%20Management-1BA0D7)
![Network Addressing](https://img.shields.io/badge/Cisco-Network%20Addressing-1BA0D7)
![CLLMSP](https://img.shields.io/badge/CLLMSP-completed-lightgrey)
![CCNP](https://img.shields.io/badge/CCNP-in%20progress%20(ENCOR%20%26%20ENARSI)-orange)
 
---
 
## ⭐ Featured Projects
 
### 1️⃣ Splunk DetectionLab for SOC training *(latest)*
**Offline SOC training environment: Windows Server 2022, Splunk and Sysmon across three hosts.**
 
A DetectionLab environment built and validated for hands-on blue team practice without internet dependency. It comes with a detailed PDF exercise guide, and I use it to investigate scenarios from the Splunk **BOTSv3** dataset.
 
📂 [`splunk-detectionlab`](./splunk-detectionlab) · `Splunk` `Sysmon` `Windows Server 2022` `BOTSv3`
 
### 2️⃣ Wazuh SOC on virtualized infrastructure
**37 → 640+ alerts after 7 custom detection rules, mapped to 6 MITRE ATT&CK tactics and PCI DSS.**
 
Wazuh (Manager, Indexer, Dashboard) deployed with Docker Compose on KVM/QEMU, monitoring Kali and Ubuntu VMs. Rules were validated with a simulated kill chain (Nmap, Hydra).
 
📂 [`soc-wazuh-docker`](./soc-wazuh-docker) · `Wazuh` `Docker Compose` `KVM/QEMU` `Bash`
 
### 3️⃣ Zero Trust Network Access (ZTNA)
**No exposed port: SSH only through the web terminal, with SSO, 4-role RBAC and WebAuthn MFA.**
 
Three-machine lab with Teleport and GitHub SSO. Wazuh integration with detections mapped to MITRE ATT&CK (T1110, T1078). The initial Keycloak/OIDC design was dropped because Teleport Community does not support it.
 
📂 [`ztna-lab`](./ztna-lab) · `Teleport` `GitHub SSO` `Wazuh` `KVM/QEMU`
 
### 4️⃣ Honeynet, IDS/IPS engine and mini-SIEM
**8 attack families detected, with automatic IP banning and a live Kill Chain view.**
 
Multi-service honeynet (SSH, HTTP, FTP) capturing credentials and payloads (Hydra, sqlmap), plus a mini-SIEM showing Kill Chain progression and a real-time traffic timeline.
 
📂 [`SOC_SIEM`](./SOC_SIEM) · `Python` `Paramiko` `Sockets` `Threading`
 
### 5️⃣ SENTRY-X: AI-assisted reconnaissance CLI
**95 tests + GitHub Actions CI, security-by-design for authorized penetration tests.**
 
Orchestrates Nmap, whois, WhatWeb, dig, curl and Nikto, analyzes the output with the Claude API, enriches findings with CVEs from NVD and produces HTML/PDF reports. Strict target/port validation, parameterized SQL, no hard-coded secrets, written-authorization traceability.
 
📂 [`OFFENSIVE_SECURITY`](./OFFENSIVE_SECURITY) · `Python` `Anthropic API` `PostgreSQL` `Docker`
 
---
 
## 📂 All Projects
 
| Project | Highlights | Stack | Folder |
|---|---|---|---|
| 🔬 Splunk DetectionLab | Offline SOC lab, 3 hosts, Sysmon telemetry, PDF exercise guide, BOTSv3 investigations | Splunk, Sysmon, Windows Server 2022 | [splunk-detectionlab](./splunk-detectionlab) |
| 🔎 Wazuh SOC | 7 custom rules, 37 → 640+ alerts | Wazuh, Docker Compose, KVM/QEMU | [soc-wazuh-docker](./soc-wazuh-docker) |
| 🏰 Zero Trust (ZTNA) | SSO, RBAC, WebAuthn MFA, no exposed port | Teleport, GitHub SSO, Wazuh | [ztna-lab](./ztna-lab) |
| 🍯 Honeynet + IDS/IPS + mini-SIEM | 8 attack families, automatic banning | Python, Paramiko, Sockets | [SOC_SIEM](./SOC_SIEM) |
| 🤖 Network anomaly detection | Isolation Forest (150 estimators) on NSL-KDD | Python, Scikit-Learn, Pandas | [MACHINE LEARNING](./MACHINE%20LEARNING) |
| 🎫 GLPI ITSM | Incident workflow with a 4h cybersecurity SLA | GLPI, Docker Compose | [glpi-itsm-security](./glpi-itsm-security) |
| 🔐 Site-to-site IPsec VPN | IKEv1, AES-256, DH14, ESP-only traffic seen in Wireshark | Cisco IOS, GNS3 | [NETWORKING & INFRA_DEFENSE](./NETWORKING%20%26%20INFRA_DEFENSE) |
| 🧱 Layer 2 hardening | DHCP Snooping, DAI, Port Security, Root/BPDU Guard | Cisco IOS | [NETWORKING & INFRA_DEFENSE](./NETWORKING%20%26%20INFRA_DEFENSE) |
| 🪟 Microsoft IT infrastructure lab | Multi-DC AD, GPO, WSUS, AD CS, linked clones (disk ÷5) | Windows Server 2022, KVM/QEMU | [microsoft-it-infra-lab](./microsoft-it-infra-lab) |
| 🛰️ SENTRY-X | AI-assisted recon and CVE enrichment, 95 tests | Python, PostgreSQL, Docker | [OFFENSIVE_SECURITY](./OFFENSIVE_SECURITY) |
| 🌐 Secure web application | PDO prepared statements, SQLi/XSS protection | PHP, MySQL | [SECURE_WEB_DEV](./SECURE_WEB_DEV) |
| 🔑 Applied cryptography | 8 systems from scratch (AES, RSA, ECC, ElGamal...) | Python | [CRYPTO](./CRYPTO) |
| 📐 Machine learning fundamentals | Regression and softmax from scratch | Python, NumPy | [MACHINE LEARNING](./MACHINE%20LEARNING) |
 
---
 
## 📈 GitHub Activity
 
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=youssef2571-cyber&show_icons=true&theme=default)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=youssef2571-cyber&layout=compact)
 
---
 
## 📬 Contact
 
I am looking for a junior SOC Analyst (L1) / Blue Team position in Rabat, Casablanca and surrounding areas, or remote.
 
📧 **Email:** youssef.hadeg.contact@gmail.com
💼 **LinkedIn:** [youssef-hadeg-248a76247](https://www.linkedin.com/in/youssef-hadeg-248a76247)
 
*Hands-on projects in defensive infrastructure, detection engineering and secure design.*
 
