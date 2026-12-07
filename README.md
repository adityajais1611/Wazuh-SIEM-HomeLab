# Wazuh SIEM Home Lab

A hands-on cybersecurity project focused on Security Information and Event Management (SIEM), log monitoring, threat detection, and security event investigation using Wazuh.

## 🎯 Project Overview

This project documents my journey of building and experimenting with a SIEM home lab using Wazuh. The objective is to understand how security events are collected, monitored, detected, and investigated in a practical environment.

## 🖥️ Lab Environment

| Component | Operating System | Purpose |
|---|---|---|
| SIEM Server | Ubuntu | Wazuh Manager, Indexer and Dashboard |
| Endpoint 1 | Kali Linux | Wazuh Agent |
| Endpoint 2 | Windows 11 | Wazuh Agent |

## 🔍 Practical Activities

- Installed and configured Wazuh Manager.
- Deployed Wazuh agents on Linux and Windows endpoints.
- Monitored authentication and system logs.
- Generated SSH authentication failures in a controlled lab environment.
- Investigated SSH brute-force alerts (Wazuh Rule ID: 2502).
- Configured Wazuh File Integrity Monitoring (FIM) for Linux system files and a dedicated test directory.
- Investigated FIM alerts for new files (Rule ID: 554) and integrity changes (Rule ID: 550).
- Experimented with Linux user activity monitoring and auditing.
- Explored security alerts and endpoint monitoring through the Wazuh Dashboard.

## 📁 Investigation Reports

- [SSH Authentication Monitoring & Investigation](investigations/ssh-brute-force-detection.md)
- [File Integrity Monitoring (FIM)](investigations/file-integrity-monitoring.md)
- [Linux User & Account Activity Monitoring](investigations/linux-user-account-management.md)

## 🛠️ Tools & Technologies

- Wazuh SIEM
- Ubuntu Linux
- Kali Linux
- Windows 11
- Linux Command Line
- SSH
- Linux Audit Logs

## 📚 Learning Objectives

- Understanding SIEM architecture.
- Log collection and analysis.
- Security event monitoring.
- Threat detection and investigation.
- Understanding security alerts and detection rules.
- Developing practical SOC Analyst skills.

## 📈 Project Status

**Status:** Ongoing

This repository will be updated as I perform more experiments, configure detection rules, investigate security events, and expand my home lab.

## ⚠️ Disclaimer

All activities are performed in my own controlled home lab environment for educational and cybersecurity learning purposes.

---

**Author:** Aditya Jaiswal  
**Focus:** Cybersecurity | Blue Team | SOC Operations
