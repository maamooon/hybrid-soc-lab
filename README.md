<div align="center">

# 🛡️ Hybrid SOC & SIEM Lab
### Attack Surface Mapping & MITRE ATT&CK Framework — End-to-End Kill Chain Simulation

[![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-v14-red?style=for-the-badge&logo=target&logoColor=white)](https://attack.mitre.org/)
[![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-0070C0?style=for-the-badge&logo=wazuh&logoColor=white)](https://wazuh.com/)
[![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Kali Linux](https://img.shields.io/badge/Kali-Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![Metasploit](https://img.shields.io/badge/Metasploit-Framework-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)](https://www.metasploit.com/)
[![Sysmon](https://img.shields.io/badge/Sysmon-v14+-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

<br/>

> **Simulated a full MITRE ATT&CK kill chain — from unauthenticated Kali attacker to Administrator shell with persistence, log clearing, and backdoor account — all detected by Wazuh in under 60 seconds.**

<br/>

| 🎯 12+ Techniques Simulated | 🗂️ 9 MITRE Tactics Covered | ⚡ MTTD < 60 Seconds | 📋 3 Custom Wazuh Rules |
|:---:|:---:|:---:|:---:|

</div>

---

## 📖 Overview

This project is a **3-node hybrid SOC lab** that simulates a realistic enterprise threat detection environment. A cloud-hosted **Wazuh SIEM** (AWS EC2) monitors a virtualized **Windows 10 victim** endpoint while a **Kali Linux** attacker executes the full cyber kill chain using industry-standard offensive tools.

Every attack phase — from initial reconnaissance to defense evasion — generates corresponding Wazuh alerts mapped to **MITRE ATT&CK tactics and techniques**, validating the detection capability of the SOC pipeline end-to-end.

This is not a CTF writeup. This is a **blue team engineering project** — the focus is on building detection, writing custom rules, and understanding what a real SOC analyst sees on their screen.

---

## 🏗️ Lab Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         LAB ENVIRONMENT                             │
│                                                                     │
│  ┌──────────────────┐        ┌──────────────────┐                  │
│  │   ATTACKER NODE  │        │   VICTIM NODE    │                  │
│  │                  │        │                  │                  │
│  │  Kali Linux      │──────▶ │  Windows 10      │                  │
│  │  VMware/VBox     │  LAN   │  VMware/VBox     │                  │
│  │                  │        │                  │                  │
│  │  • Nmap          │        │  • Sysmon v14+   │                  │
│  │  • Metasploit    │        │  • Wazuh Agent   │                  │
│  │  • Evil-WinRM    │        │  • WinRM Enabled │                  │
│  └──────────────────┘        └────────┬─────────┘                  │
│                                       │ Wazuh Agent                │
│                                       │ (TCP 1514/1515)            │
│                              ┌────────▼─────────┐                  │
│                              │   SIEM / SOC     │                  │
│                              │                  │                  │
│                              │  AWS EC2         │                  │
│                              │  Wazuh All-in-One│                  │
│                              │                  │                  │
│                              │  • Manager       │                  │
│                              │  • Indexer       │                  │
│                              │  • Dashboard     │                  │
│                              └──────────────────┘                  │
└─────────────────────────────────────────────────────────────────────┘
```

| Component | Details |
|-----------|---------|
| **SIEM Platform** | Wazuh (All-in-One) on AWS EC2 — Manager, Indexer, Dashboard |
| **Attacker** | Kali Linux — Nmap, Metasploit Framework, Evil-WinRM |
| **Victim** | Windows 10 — Wazuh Agent + Sysmon v14+ (SwiftOnSecurity config, 100+ rules) |
| **Framework** | MITRE ATT&CK Enterprise — TA0043 through TA0005 |
| **Custom Rules** | 3 authored in `/var/ossec/etc/rules/local_rules.xml` |

---

## ⚔️ Attack Kill Chain

The full attack lifecycle was simulated in sequence. Each phase includes the tool used and the Wazuh detection it triggered.

### Phase 1 — Reconnaissance `TA0043`
| Step | Tool | Command | MITRE |
|------|------|---------|-------|
| Host Discovery | Nmap | `nmap -sn 192.168.56.0/24` | T1595 |
| Port & Service Scan | Nmap | `nmap -sV -sC -O -p- <victim>` | T1046 |

**Finding:** WinRM (port 5985) and SMB (445) confirmed open. OS identified as Windows 10.

---

### Phase 2 — Initial Access `TA0001`
| Step | Tool | Detail | MITRE |
|------|------|--------|-------|
| SMB Brute Force | Metasploit `smb_login` | rockyou.txt wordlist, THREADS 4 | T1110 |
| Remote Shell | Evil-WinRM v3.9 | `evil-winrm -i <victim> -u administrator -p <pass>` | T1078 |

**Result:** Full PowerShell shell as `windows\administrator` with `SeImpersonatePrivilege`.

**Wazuh Detections:**
- Rule **60204** (Level 10) — Multiple Windows logon failures `T1110`
- Rule **60122** (Level 5) — Logon failure cluster
- Custom Rule **100004** (Level 13) — SOC Lab: SMB brute force detected `T1110.001`
- Rule **92652** (Level 6) — Successful Remote Logon, NTLM — possible Pass-the-Hash `T1550.002`

---

### Phase 3 — Execution `TA0002`
| Step | Tool | Command | MITRE |
|------|------|---------|-------|
| Privilege Enumeration | Evil-WinRM | `whoami /priv` | T1059.001 |
| System Enumeration | Evil-WinRM | `dir`, `ipconfig /all` | T1059.003 |

**Result:** Full administrator privileges confirmed including `SeDelegateSessionUserImpersonatePrivilege`.

---

### Phase 4 — Persistence `TA0003`
| Step | Command | Event | MITRE |
|------|---------|-------|-------|
| Registry Run Key | `reg add HKCU\...\Run /v WindowsUpdate /d "cmd.exe"` | Sysmon EID 13 | T1547.001 |
| Scheduled Task | `schtasks /create /tn "SystemCheck" /sc onlogon /ru system` | EID 4698 | T1053.005 |

---

### Phase 5 — Defense Evasion & Privilege Escalation `TA0005 / TA0004`
| Step | Command | Event | MITRE |
|------|---------|-------|-------|
| Clear Security Log | `wevtutil cl Security` | EID 1102 | T1070.001 |
| Create Backdoor User | `net user attacker cracked!! /add` | EID 4720 | T1136.001 |
| Escalate to Admin | `net localgroup administrators attacker /add` | EID 4732 | T1098 |

**Wazuh Detections:**
- Rule **60154** (Level 12) — Administrators group changed `T1484`
- Custom Rule **100001** (Level 12) — SOC Lab: New local user account created `T1136.001`
- Custom Rule **100002** (Level 14) — SOC Lab: User added to Administrators group `T1098`

---

## 🗺️ MITRE ATT&CK Coverage

| Tactic | ID | Technique | Tool | Wazuh Rule |
|--------|----|-----------|------|------------|
| Reconnaissance | T1046 | Network Service Scanning | Nmap | Rule 533 |
| Reconnaissance | T1595 | Active Scanning | Nmap | Rule 5715 |
| Initial Access | T1110 | Brute Force | Metasploit smb_login | Rule 60204 + Custom 100004 |
| Initial Access | T1078 | Valid Accounts | Evil-WinRM | Rule 92652 |
| Execution | T1059.001 | PowerShell | Evil-WinRM shell | Sysmon EID 1 |
| Execution | T1059.003 | Windows Command Shell | cmd.exe | Sysmon EID 1 |
| Persistence | T1547.001 | Registry Run Keys | reg add | Sysmon EID 13 |
| Persistence | T1053.005 | Scheduled Task | schtasks | EID 4698 |
| Persistence | T1098 | Account Manipulation | net localgroup | Custom Rule 100002 (L14) |
| Privilege Escalation | T1136.001 | Create Local Account | net user | Custom Rule 100001 (L12) |
| Defense Evasion | T1070.001 | Clear Event Logs | wevtutil | EID 1102 |
| Lateral Movement | T1550.002 | Pass the Hash (NTLM) | Evil-WinRM | Rule 92652 |

---

## 🔧 Custom Wazuh Rules

Three custom detection rules were authored in `local_rules.xml` on the Wazuh manager to extend built-in detection coverage:

```xml
<!-- New local user account created — Event ID 4720 -->
<rule id="100001" level="12">
  <if_sid>60106</if_sid>
  <field name="win.system.eventID">^4720$</field>
  <description>SOC Lab: New local user account created</description>
  <mitre><id>T1136.001</id></mitre>
</rule>

<!-- User added to Administrators group — Event ID 4732 -->
<rule id="100002" level="14">
  <if_sid>60144</if_sid>
  <description>SOC Lab: User added to Administrators group</description>
  <mitre><id>T1098</id></mitre>
</rule>

<!-- SMB brute force — 5 failures in 60 seconds -->
<rule id="100004" level="13" frequency="5" timeframe="60">
  <if_matched_sid>60122</if_matched_sid>
  <description>SOC Lab: SMB brute force attack detected - multiple failures</description>
  <mitre><id>T1110.001</id></mitre>
</rule>
```

> Rule 100002 at **Level 14** was the highest severity alert generated in this lab — fired within seconds of the backdoor account being added to Administrators.

---

## 📂 Repository Structure

```
hybrid-soc-mitre-lab/
├── README.md
├── report/
│   └── Mamoon_SOC_MITRE_Report.pdf     # Full technical report
├── rules/
│   └── local_rules.xml                  # Custom Wazuh detection rules
├── config/
│   └── ossec.conf                       # Wazuh agent config (Sysmon channel)
└── screenshots/
    ├── 01_sysmon_service_running.jpg
    ├── 02_ossec_conf_sysmon_channel.jpg
    ├── 03_nmap_port_scan.jpg
    ├── 04_firewall_inbound_rules.jpg
    ├── 05_metasploit_smb_bruteforce.jpg
    ├── 06_wazuh_failed_login_alerts.jpg
    ├── 07_victim_prep_lockout_removed.jpg
    ├── 08_evilwinrm_remote_shell.jpg
    ├── 09_wazuh_successful_logon_alert.jpg
    ├── 10_persistence_registry_schtask.jpg
    ├── 11_defense_evasion_log_clear.jpg
    ├── 12_wazuh_privesc_alerts.jpg
    ├── 13_custom_wazuh_rules.jpg
    └── 14_custom_rule_100002_fired.jpg
```

---

## 🛠️ Tools & Technologies

| Category | Tool | Purpose |
|----------|------|---------|
| SIEM | [Wazuh](https://wazuh.com/) | Log aggregation, correlation, alerting |
| Endpoint Telemetry | [Sysmon v14+](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | High-fidelity Windows event logging |
| Sysmon Config | [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config) | 100+ detection rules |
| Recon | [Nmap](https://nmap.org/) | Port scanning, service enumeration |
| Exploitation | [Metasploit Framework](https://www.metasploit.com/) | SMB credential brute force |
| Remote Access | [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) | Post-exploitation shell via WinRM |
| Cloud Infrastructure | AWS EC2 | Wazuh SIEM hosting |
| Framework | [MITRE ATT&CK](https://attack.mitre.org/) | Technique mapping and coverage |
| Virtualization | VMware / VirtualBox | Isolated lab network |

---

## 📋 Key Takeaways

- **Sysmon is non-negotiable.** Without it, most of the execution and persistence techniques are invisible. The SwiftOnSecurity config alone covered 80% of the detections without any custom tuning.
- **Custom rules multiply your visibility.** The three rules written for this lab caught behaviours that the built-in ruleset assigned only medium severity — bumping them to Level 12–14 ensures they surface immediately in a real SOC queue.
- **Evil-WinRM is quieter than Metasploit.** WinRM-based shells generate fewer noisy Sysmon events than a Meterpreter session, making NTLM-based lateral movement harder to distinguish from legitimate admin activity.
- **Log clearing (T1070.001) is detectable before it works.** Wazuh receives the EID 1102 event via the agent before the log is wiped locally — forwarding to a remote SIEM defeats this evasion technique entirely.
- **MTTD under 60 seconds** was achieved consistently. The bottleneck is analyst queue time, not detection speed — which is where tuned alert levels and MITRE tagging matter most.

---

## 📄 Full Report

The complete technical report (40+ pages) covers the full kill chain with annotated screenshots, alert analysis, MITRE mapping table, and remediation recommendations.

📥 **[Download PDF Report](report/Mamoon_SOC_MITRE_Report.pdf)**

---

## 👤 Author

**Mamoon Ahmad**
BSc Computer Science — FAST NUCES Lahore (2022–2026)

[![GitHub](https://img.shields.io/badge/GitHub-maamooon-181717?style=flat-square&logo=github)](https://github.com/maamooon)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-maamooon-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/maamooon)
[![Email](https://img.shields.io/badge/Email-mamoonahmad.dev@gmail.com-D14836?style=flat-square&logo=gmail)](mailto:mamoonahmad.dev@gmail.com)

---

<div align="center">
<sub>Built for learning. Documented for the blue team community.</sub>
</div>
