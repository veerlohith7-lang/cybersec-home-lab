# 🛡️ Cybersecurity Home Lab — PRJ-01

[![Project Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)](https://github.com)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-2026.1-557C94?style=flat-square&logo=kalilinux&logoColor=white)](https://www.kali.org)
[![VirtualBox](https://img.shields.io/badge/VirtualBox-7.x-183A61?style=flat-square&logo=virtualbox&logoColor=white)](https://www.virtualbox.org)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-macOS_Intel-000000?style=flat-square&logo=apple&logoColor=white)](https://apple.com)

> **A fully isolated cybersecurity lab built from scratch — the foundation for all offensive and defensive security projects in this portfolio.**

---

## 📋 Overview

This project establishes a safe, isolated virtual environment for practising cybersecurity techniques without risk to real systems or the internet. It uses VirtualBox to run two virtual machines in a sandboxed private network:

- **Kali Linux** — the attacker machine, fully equipped with security testing tools
- **Metasploitable 2** — an intentionally vulnerable target machine with 20+ exploitable services

The lab is designed to replicate real-world security testing environments used by penetration testers and SOC analysts, while maintaining complete network isolation from the host system and the internet.

---

## 🏗️ Architecture

```
                        ┌─────────────────────────────────────────────────┐
                        │           Host Machine                          │
                        │   iMac 27-inch 2019 | macOS Monterey 12.7.6    │
                        │   Intel Core i5 | 8 GB RAM | 600 GB SSD        │
                        │   Hypervisor: VirtualBox 7.x                   │
                        │                                                 │
    [Internet]          │   ┌──────────────────────┐                     │
        │               │   │    Kali Linux 2026.1  │                     │
        │  NAT (eth0)   │   │    Role: Attacker     │                     │
        └───────────────┼──►│    IP: 10.0.2.15      │                     │
                        │   │    (internet via NAT)  │                     │
                        │   │                        │  Host-Only (eth1)  │
                        │   │    IP: 192.168.56.3   │◄───────────────────►│
                        │   └──────────────────────┘   192.168.56.0/24   │
                        │                                                 │
                        │   ┌──────────────────────┐                     │
                        │   │  Metasploitable 2     │                     │
                        │   │  Role: Target         │                     │
                        │   │  IP: 192.168.56.2     │◄───────────────────►│
                        │   │  ⛔ NO Internet        │  Host-Only only    │
                        │   └──────────────────────┘                     │
                        │                                                 │
                        └─────────────────────────────────────────────────┘
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for full technical details.

---

## 💻 Virtual Machines

| VM | OS | Role | IP Address | Credentials |
|---|---|---|---|---|
| Kali Linux | Debian Rolling (2026.1) | Attacker / Analyst | 192.168.56.3 (lab) / 10.0.2.15 (NAT) | kali / kali |
| Metasploitable 2 | Ubuntu 8.04 LTS (32-bit) | Vulnerable Target | 192.168.56.2 | msfadmin / msfadmin |

---

## 🌐 Network Configuration

| Adapter | VM | Type | Purpose |
|---|---|---|---|
| eth0 | Kali | NAT | Internet access for tool updates |
| eth1 | Kali | Host-Only (vboxnet0) | Isolated lab attack network |
| eth0 | Metasploitable | Host-Only (vboxnet0) | Lab network only — zero internet access |

**Subnet:** `192.168.56.0/24`  
**DHCP Range:** `192.168.56.1` → `192.168.56.199`

---

## 🔍 Initial Nmap Reconnaissance

Running a service version scan (`nmap -sV`) against Metasploitable from Kali reveals a large attack surface — all services are intentionally vulnerable for training purposes:

```
PORT      STATE  SERVICE     VERSION
21/tcp    open   ftp         vsftpd 2.3.4
22/tcp    open   ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp    open   telnet      Linux telnetd
25/tcp    open   smtp        Postfix smtpd
53/tcp    open   domain      ISC BIND 9.4.2
80/tcp    open   http        Apache httpd 2.2.8
111/tcp   open   rpcbind     2 (RPC #100000)
139/tcp   open   netbios-ssn Samba smbd 3.X - 4.X
445/tcp   open   netbios-ssn Samba smbd 3.0.20-Debian
512/tcp   open   exec        netkit-rsh rexecd
513/tcp   open   login
514/tcp   open   tcpwrapped
1099/tcp  open   java-rmi    GNU Classpath grmiregistry
1524/tcp  open   bindshell   Metasploitable root shell ⚠️
2049/tcp  open   nfs         2-4 (RPC #100003)
2121/tcp  open   ftp         ProFTPD 1.3.1
3306/tcp  open   mysql       MySQL 5.0.51a-3ubuntu5
3632/tcp  open   distccd     distccd v1 ((GNU) 4.2.4)
5432/tcp  open   postgresql  PostgreSQL 8.3.0 - 8.3.7
5900/tcp  open   vnc         VNC protocol 3.3
6000/tcp  open   X11         (access denied)
6667/tcp  open   irc         UnrealIRCd
6697/tcp  open   irc         UnrealIRCd
8009/tcp  open   ajp13       Apache Jserv Protocol v1.3
8180/tcp  open   http        Apache Tomcat/Coyote JSP engine 1.1

Nmap done: 1 IP address (1 host up) scanned in 12.87 seconds
```

> ⚠️ **Notable finding:** Port 1524 exposes a **root shell** with no authentication — a deliberately planted backdoor used for training exploitation techniques.

Full scan output saved in [`scans/nmap-initial-scan.txt`](scans/nmap-initial-scan.txt)

---

## ✅ Verification Tests Passed

| Test | Command | Expected Result | Status |
|---|---|---|---|
| Lab connectivity | `ping -c 4 192.168.56.2` | 0% packet loss | ✅ PASS |
| Internet access | `ping -c 4 google.com` | 0% packet loss | ✅ PASS |
| Target isolation | `ping google.com` from Metasploitable | Network unreachable | ✅ PASS |
| Service discovery | `nmap -sV 192.168.56.2` | 23+ open ports | ✅ PASS |
| Web interface | Browse `http://192.168.56.2` in Kali | DVWA landing page | ✅ PASS |

---

## 🧠 What I Learned

**Virtualisation concepts**
- How hypervisors create isolated OS environments on shared hardware
- Difference between NAT, Host-Only, Bridged, and Internal networking modes
- Why Host-Only isolation prevents vulnerable VMs from reaching the internet
- Snapshot management — creating restore points before every experiment

**Networking fundamentals**
- TCP/IP subnetting and DHCP assignment in virtualised environments  
- How network segmentation works in real enterprise security architecture
- Why Metasploitable must be isolated (attack surface exposure risk)
- VirtualBox virtual adapter configuration and troubleshooting

**Security reconnaissance**
- How Nmap performs service version detection (`-sV` flag)
- Reading and interpreting port scan output — what each open port represents
- Identifying high-risk services: vsftpd 2.3.4 (backdoor), bindshell on 1524 (root access), distccd (CVE-2004-2687)
- Understanding why outdated software versions are critical vulnerabilities

**Tools used**
- VirtualBox 7.x — hypervisor and VM management
- Kali Linux 2026.1 — security testing platform
- Nmap — network reconnaissance and service fingerprinting
- VirtualBox Host Network Manager — isolated lab network creation

---

## 🛠️ Tools & Technologies

![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Nmap](https://img.shields.io/badge/Nmap-4B8BBE?style=for-the-badge)

---

## 📁 Repository Structure

```
cybersec-home-lab/
├── README.md                    ← You are here
├── docs/
│   ├── ARCHITECTURE.md          ← Detailed technical architecture
│   ├── SETUP-GUIDE.md           ← Step-by-step setup instructions
│   └── TROUBLESHOOTING.md       ← Common issues and fixes
├── scans/
│   └── nmap-initial-scan.txt    ← Full Nmap output
├── configs/
│   └── vm-settings.md           ← VM configuration reference
├── screenshots/
│   └── README.md                ← Screenshot documentation guide
└── .gitignore
```

---

## 🚀 Next Projects Building on This Lab

| Project | Description | Status |
|---|---|---|
| [PRJ-02 — Port Scanner](../port-scanner) | Python TCP port scanner targeting this lab | 🔄 In Progress |
| [PRJ-03 — Password Toolkit](../password-toolkit) | Hash analysis and cracking demo | 📋 Planned |
| [PRJ-04 — AI Phishing Analyzer](../phishing-analyzer) | LLM-powered email threat detection | 📋 Planned |
| [PRJ-05 — Mini SOC](../mini-soc) | Splunk SIEM with live alerting | 📋 Planned |
| [PRJ-06 — Web App Pentest](../web-pentest) | DVWA and Juice Shop exploitation | 📋 Planned |

---

## 👤 About

**Lohith** — Cybersecurity Engineering Student, George Mason University  
GPA: 3.7 | Rising Sophomore | Focus: AI-integrated security  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat-square&logo=github)](https://github.com/your-username)

---

## ⚠️ Disclaimer

This lab is for **educational purposes only**. All attack techniques are practised exclusively against intentionally vulnerable systems in a fully isolated private network. Never use these techniques against systems you do not own or have explicit written permission to test.
