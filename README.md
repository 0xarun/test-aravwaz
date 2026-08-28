# 🛡️ Wazuh SOC Home Lab

> A hands-on Security Operations Center (SOC) home lab focused on SIEM deployment, endpoint monitoring, attack simulation, security detection, log analysis, and incident response.

## 📌 Project Overview

This project documents the development of a practical SOC home lab using **Wazuh**, Windows Server, Active Directory, Ubuntu, and security testing techniques.

The lab was designed to simulate a simplified SOC environment where security events are generated, collected, detected, investigated, and documented.

### SOC Investigation Workflow

```text
Lab Environment
      ↓
Endpoint / Server
      ↓
Wazuh Agent
      ↓
Wazuh SIEM Detection Engine
      ↓
Security Alert
      ↓
SOC Investigation
      ↓
Incident Report
```

Full architecture diagram: [docs/architecture.md](./docs/architecture.md)

---

## 🎯 Objectives

- Build a practical SOC environment
- Deploy and configure Wazuh SIEM
- Monitor Linux endpoints
- Understand security event collection
- Simulate controlled attacks in an isolated environment
- Detect suspicious authentication activity
- Analyze security alerts and logs
- Investigate security incidents
- Document findings using an incident-response workflow

---

## 🏗️ Lab Environment

| Component      | Purpose                                         |
| --------------- | ------------------------------------------------ |
| Windows Server  | Active Directory / Windows lab environment       |
| Ubuntu          | Endpoint and security testing                    |
| Wazuh Manager   | SIEM and security monitoring                     |
| Wazuh Agent     | Endpoint telemetry collection                    |
| SSH             | Attack simulation and authentication monitoring  |
| VirtualBox      | Virtual lab infrastructure                       |
| GitHub          | Project documentation and portfolio              |

---

## 🔐 Lab Stages

| # | Stage | Description |
|---|-------|-------------|
| 01 | [Active Directory](./docs/01-active-directory.md) | Windows Server / AD environment for enterprise identity and endpoint administration |
| 02 | [Wazuh Deployment](./docs/02-wazuh-deployment.md) | Deployed the Wazuh Manager appliance and verified the platform |
| 03 | [Agent Setup](./docs/03-agent-setup.md) | Installed and configured the Wazuh Agent on the Ubuntu endpoint |
| 04 | [Verification](./docs/04-verification.md) | Verified Wazuh Manager ↔ Agent communication and telemetry collection |
| 05 | [Attack Simulation](./docs/05-attack-simulation.md) | Controlled SSH brute-force attack against the monitored endpoint |
| 06 | [Detection & Analysis](./docs/06-detection-analysis.md) | Investigated the resulting Wazuh alerts and authentication events |
| 07 | [Incident Response](./docs/07-incident-response.md) | Documented the activity as a full incident report |

---

## 📸 Screenshot Highlights

<table>
<tr>
<td><img src="./screenshots/01-deployment-04-wazuh-dashboard.png" width="400"/><br/>Wazuh Dashboard</td>
<td><img src="./screenshots/02-agent-setup-05-agent-active-in-wazuh.png" width="400"/><br/>Agent Active in Wazuh</td>
</tr>
<tr>
<td><img src="./screenshots/05-detection-analysis-03-brute-force-alert.png" width="400"/><br/>Brute-Force Alert</td>
<td><img src="./screenshots/05-detection-analysis-09-rule-5712-brute-force-details.png" width="400"/><br/>Rule 5712 Detection Details</td>
</tr>
</table>

All screenshots (44 total) live in a single [`/screenshots`](./screenshots) folder, prefixed by stage so they stay in order and each doc page links only to the ones it uses — see the [Evidence Index](./docs/evidence-index.md) for the full list.

---

## 🧰 Tools & Technologies

**Operating Systems:** Windows Server · Windows 11 · Ubuntu Linux
**Security:** Wazuh · SIEM · Security monitoring · Log analysis · Incident response
**Networking:** TCP/IP · DNS · SSH · Network troubleshooting
**Infrastructure:** VirtualBox
**Documentation:** Markdown · GitHub

---

## 📊 Skills Demonstrated

SIEM deployment · Endpoint monitoring · Log analysis · Security alert investigation · Linux administration · Windows administration · Active Directory · Authentication monitoring · Attack simulation · Detection analysis · Incident documentation · Basic incident response

---

## 🔎 Investigation Methodology

```text
01. Prepare
      ↓
02. Generate Security Event
      ↓
03. Collect Telemetry
      ↓
04. Detect Alert
      ↓
05. Investigate
      ↓
06. Identify Findings
      ↓
07. Respond
      ↓
08. Document
      ↓
09. Improve Detection
```

---

## 📚 Key Learning Outcomes

This project helped build an understanding of how a SOC environment connects:

**Endpoints → Agents → SIEM → Alerts → Investigation → Incident Response**

It also provided hands-on experience with security monitoring rather than relying only on theoretical cybersecurity concepts.

---

## 🚀 Future Improvements

- Windows endpoint monitoring with Wazuh
- File Integrity Monitoring
- Windows authentication attack detection
- PowerShell activity monitoring
- Malware detection exercises
- Network traffic analysis
- MITRE ATT&CK mapping
- Custom Wazuh detection rules
- Automated response
- Additional incident-response scenarios

---

## 📁 Repository Structure

```text
Wazuh-SOC-Home-Lab/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── 01-active-directory.md
│   ├── 02-wazuh-deployment.md
│   ├── 03-agent-setup.md
│   ├── 04-verification.md
│   ├── 05-attack-simulation.md
│   ├── 06-detection-analysis.md
│   ├── 07-incident-response.md
│   └── evidence-index.md
└── screenshots/
    └── (44 images, prefixed by stage: 01-deployment-*, 02-agent-setup-*,
        03-verification-*, 04-attack-simulation-*, 05-detection-analysis-*)
```

---

## ⚠️ Disclaimer

All attack simulations and security testing activities documented in this repository were performed in an isolated, authorized home-lab environment for educational and defensive security purposes.

---

## 👨‍💻 Author

**Aravindan K**

Aspiring SOC Analyst | IT Support | Cybersecurity Enthusiast

> **Learn → Build → Detect → Investigate → Document**
