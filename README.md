# 🏭 SABIC Summer Internship Projects

> A collection of cybersecurity and IT infrastructure projects completed during my summer internship at **SABIC** (Saudi Basic Industries Corporation).

**Intern:** Elaf Alharbi

**Organization:** SABIC

**Period:** Summer 2025

---

## 📂 Projects Overview

| # | Project | Topics | Type |
|---|---------|--------|------|
| 01 | [Virtual Lab Environment & Network Setup](#01-virtual-lab-environment--network-setup) | VirtualBox, Windows Server, Linux, Active Directory | Report |
| 02 | [Designing and Securing a Windows IT Environment](#02-designing-and-securing-a-windows-it-environment) | AD DS, OUs, GPOs, Backup, Hardening | Presentation |
| 03 | [Comprehensive Windows Server Security](#03-comprehensive-windows-server-security) | Windows Defender, GPOs, Threat Simulation, PowerShell | Presentation |
| 04 | [Phishing Simulation Campaign](#04-phishing-simulation-campaign) | Gophish, Email Analysis, Header Analysis, URL Analysis | Report |

---

## 01 Virtual Lab Environment & Network Setup

**📅 Date:** July 2025

**📄 Type:** Detailed Report

### Overview

Built a complete multi-VM virtual lab environment simulating an enterprise IT infrastructure using Oracle VirtualBox. The lab integrates Windows Server, Windows 10, and Ubuntu Linux — all interconnected over a Bridged + NAT network with domain services, SSH, web server, and security hardening.

### Environment

| VM | Role | IP |
|---|---|---|
| Windows Server | Domain Controller, DNS | 192.168.10.10 |
| Windows 10 | Domain Client | 192.168.10.20 |
| Ubuntu Linux | Web Server, SSH Server | 192.168.10.30 |

### Key Tasks

- Configured VirtualBox with Bridged + NAT adapters
- Promoted Windows Server to Domain Controller (`interns.lab`)
- Joined Windows 10 to domain and verified domain login
- Installed Apache2 and OpenSSH on Ubuntu
- Set up shared folders accessible from Windows VMs
- Applied security hardening on all VMs
- Exported Linux VM as `.ova` file
- Took snapshots at each major milestone

### Tools Used

`VirtualBox` `Windows Server 2022` `Windows 10` `Ubuntu 22.04` `Apache2` `OpenSSH` `UFW`

---

## 02 Designing and Securing a Windows IT Environment

**📅 Date:** July 27, 2025

**📄 Type:** Presentation

### Overview

Designed an enterprise-level Windows IT infrastructure simulating an **Operational Technology (OT)** environment. Focused on Active Directory architecture, role-based Group Policy enforcement, backup strategy, and system hardening.

### Key Tasks

- Installed and configured **Active Directory Domain Services (AD DS)**
- Configured **DNS** with Forward and Reverse Lookup Zones
- Built a full **OT-simulated OU structure** (Devices, HMIs, PLCs, SCADA, Users)
- Deployed **9 role-based GPOs** tailored per organizational unit:
  - Device Security Baseline
  - Hardened Workstation Policy
  - HMI Lockdown Policy
  - SCADA Server Hardening
  - Admin Account Policy
  - Engineering User Policy
  - Operator Access Policy
  - Service Account Restrictions
  - User Security Baseline
- Configured **Acronis Cyber Protect** for weekly full + daily incremental backups
- Hardened Windows Server by disabling unnecessary services

### Tools Used

`Active Directory` `Group Policy Management` `DNS Manager` `Acronis Cyber Protect` `Windows Server 2022`

---

## 03 Comprehensive Windows Server Security

**📅 Date:** August 7, 2025

**📄 Type:** Presentation

### Overview

Secured a Windows Server environment using Microsoft's recommended security baselines. Covered enabling Windows Defender, deploying custom GPOs, simulating malware threats using EICAR, and automating security reporting with PowerShell.

### Key Tasks

- Downloaded and reviewed **Microsoft Security Compliance Toolkit** (Windows Server 2022 Baseline)
- Enabled **Windows Defender** real-time protection and Controlled Folder Access via PowerShell
- Created custom **Defender GPO** with scheduled scans, cloud protection, and behavior monitoring
- Blocked USB/removable storage via GPO
- Simulated malware using the **EICAR test file** — Defender detected it successfully
- Analyzed detection logs in **Event Viewer** (Event ID 1116)
- Automated Defender reporting with a **PowerShell script** exporting to CSV

### PowerShell Highlights

```powershell
# Enable Defender protections
Set-MpPreference -DisableRealtimeMonitoring $false
Set-MpPreference -EnableControlledFolderAccess Enabled

# List detected threats
Get-MpThreat

# Force GPO update
gpupdate /force
```

### Tools Used

`Windows Defender` `Group Policy Management` `PowerShell` `Event Viewer` `Microsoft Security Compliance Toolkit`

---

## 04 Phishing Simulation Campaign

**📅 Date:** July 2025

**📄 Type:** Detailed Report

### Overview

Conducted an authorized phishing simulation campaign using **Gophish** to assess employee security awareness. The report also includes a full technical analysis of a real-world phishing email — examining headers, URLs, and indicators of compromise using industry-standard tools.

### Campaign Design

- **Platform:** Gophish (self-hosted)
- **Themes:** Grammarly (50% off Pro) and Facebook
- **SMTP:** Configured via Gmail SMTP
- **Landing Page:** Replica Grammarly login page to capture credentials (for awareness only)

### Campaign Results

| Metric | Value |
|--------|-------|
| Emails Sent | 2 |
| Emails Opened | 2 (100%) |
| Links Clicked | 2 (100%) |
| Credentials Entered | 2 (100%) |
| Emails Reported | 0 |

> **Finding:** 100% click and credential submission rate — highlights critical need for security awareness training.

### Phishing Analysis (Real Email)

Analyzed a real suspicious email titled *"Last Chance! Career Webinar + Free Book!"* impersonating Unity, redirecting to a fake Dribbble login page with a Google credential harvester.

**Analysis Steps:**

1. **Header Analysis** — using MailHeader.org: identified `X-Mailer: gophish`, empty Reply-To, unusual routing (Saudi Telecom → Google South Korea)
2. **URL Extraction** — using CyberChef: extracted embedded URLs from email body
3. **URL Scanning** — using URLscan.io: verified domain reputation and redirection chain
4. **Phishing Detection** — using CheckPhish.ai: confirmed phishing indicators

**Verdict:** ✅ Confirmed phishing attempt

### Recommendations

- Implement mandatory security awareness training
- Deploy Multi-Factor Authentication (MFA)
- Enable advanced email filtering (anti-phishing)
- Establish easy phishing reporting mechanism
- Schedule recurring phishing simulations

### Tools Used

`Gophish` `MailHeader.org` `CyberChef` `URLscan.io` `CheckPhish.ai` `Gmail SMTP`

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|----------|--------|
| Virtualization | VirtualBox, VM configuration, snapshots, OVA export |
| Windows Server | Active Directory, DNS, DHCP, Domain Controller, GPOs |
| Linux Administration | Ubuntu, Apache2, OpenSSH, UFW, systemctl |
| Security | Windows Defender, security baselines, hardening, MFA |
| Threat Simulation | Phishing campaigns, EICAR testing, malware detection |
| Email Forensics | Header analysis, URL analysis, IOC identification |
| Automation | PowerShell scripting, automated reporting |
| Backup | Acronis Cyber Protect, incremental backup strategies |

---

## 📁 Repository Structure

```
SABIC-Internship-Projects/
├── README.md
├── 01_Virtual-Lab-Environment/
│   └── Virtual_Environment_and_Network_Setup_Report.pdf
├── 02_Windows-IT-Environment/
│   └── Designing_and_Securing_a_Windows_IT_Environment.pdf
├── 03_Windows-Server-Security/
│   └── Comprehensive_Windows_Server_Security.pdf
└── 04_Phishing-Simulation/
    └── Phishing_Analysis_Report.pdf
```

---

> ⚠️ **Disclaimer:** All phishing simulations and security testing were conducted in a controlled environment with proper authorization for educational and defensive purposes only.

---

*Summer Internship — SABIC, 2025*
