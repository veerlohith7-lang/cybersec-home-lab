# 🏗️ Lab Architecture — Technical Deep Dive

## Overview

This document describes the complete technical architecture of the PRJ-01 cybersecurity home lab, including network design decisions, virtualisation configuration, and security rationale.

---

## Physical Host

| Component | Specification |
|---|---|
| Machine | Apple iMac 27-inch (2019) |
| CPU | Intel Core i5, 3 GHz, 6-Core |
| Architecture | x86_64 (Intel) |
| RAM | 8 GB DDR4 2667 MHz |
| Storage | 600 GB SSD (internal) |
| OS | macOS Monterey 12.7.6 |
| Hypervisor | Oracle VirtualBox 7.x |

**Why Intel x86 matters for security labs:** All professional security VMs (Kali, Metasploitable, vulnerable Windows targets, CTF images) are compiled for x86_64. An Intel Mac runs these natively at full speed without emulation — critical for running multiple VMs simultaneously.

---

## Network Design

### Topology Diagram

```
                    ╔═══════════════════════════════════════════════╗
                    ║         iMac Host (macOS Monterey)            ║
                    ║                                               ║
  [Internet]        ║  ┌─────────────────────────────────────────┐ ║
      │             ║  │         Kali Linux 2026.1               │ ║
      │             ║  │         (Attacker Machine)              │ ║
      │  NAT        ║  │                                         │ ║
      └─────────────╬──┤  eth0: 10.0.2.15  (NAT — internet)     │ ║
                    ║  │  eth1: 192.168.56.3 (Host-Only — lab)   │ ║
                    ║  └───────────────┬─────────────────────────┘ ║
                    ║                  │                            ║
                    ║     Host-Only Network: 192.168.56.0/24       ║
                    ║     vboxnet0 | Gateway: 192.168.56.1         ║
                    ║                  │                            ║
                    ║  ┌───────────────┴─────────────────────────┐ ║
                    ║  │       Metasploitable 2                  │ ║
                    ║  │       (Vulnerable Target)               │ ║
                    ║  │                                         │ ║
                    ║  │  eth0: 192.168.56.2 (Host-Only only)   │ ║
                    ║  │                                         │ ║
                    ║  │  ⛔ NO internet connection              │ ║
                    ║  └─────────────────────────────────────────┘ ║
                    ║                                               ║
                    ╚═══════════════════════════════════════════════╝
```

### Network Modes Explained

**NAT (Network Address Translation) — Kali eth0**
- VirtualBox acts as a router between the VM and the host's internet connection
- The VM gets a private IP (10.0.2.x) and traffic is masqueraded through the host
- Used for: downloading updates, fetching tools, accessing internet resources from Kali
- Security: Kali cannot be reached from the internet (inbound connections blocked)

**Host-Only Network — vboxnet0**
- A completely private network existing only between VMs and the host machine
- No routing to the internet exists in this network
- VMs can communicate with each other and with the host, but not beyond
- Used for: all attack traffic between Kali and Metasploitable
- Subnet: 192.168.56.0/24
- Gateway: 192.168.56.1 (VirtualBox virtual adapter on the host)

### Why This Design?

This dual-adapter design for Kali is intentional and mirrors professional penetration testing environments:

1. **Kali needs internet** to receive tool updates, download exploits, and access documentation — hence NAT on eth0
2. **Kali needs lab access** to attack Metasploitable — hence Host-Only on eth1  
3. **Metasploitable must never reach the internet** — a machine with 20+ unpatched vulnerabilities reaching the internet would be immediately compromised. Host-Only only on its single adapter enforces this isolation by design, not just policy.

---

## Virtual Machine Specifications

### Kali Linux

| Setting | Value | Rationale |
|---|---|---|
| OS | Debian Rolling (2026.1) | Latest security toolset |
| Architecture | AMD64 (x86_64) | Full tool compatibility |
| RAM | 2048 MB | Sufficient for 8 GB host |
| CPU cores | 2 | Parallel tool execution |
| Video RAM | 128 MB | GUI desktop performance |
| Storage | 80 GB (dynamic) | Tool installations + captures |
| Adapter 1 | NAT | Internet for updates |
| Adapter 2 | Host-Only (vboxnet0) | Lab attack network |
| Guest Additions | Installed | Resolution scaling |

**Pre-installed security tools include:**
- Nmap — network reconnaissance
- Metasploit Framework — exploitation platform
- Burp Suite — web application testing
- Wireshark — packet capture and analysis
- John the Ripper — password cracking
- Hashcat — GPU-accelerated hash cracking
- Hydra — online password attacks
- Nikto — web server scanner
- SQLmap — SQL injection automation
- Aircrack-ng — wireless security testing

### Metasploitable 2

| Setting | Value | Rationale |
|---|---|---|
| OS | Ubuntu 8.04 LTS (32-bit) | Intentionally outdated for training |
| Architecture | x86 (32-bit) | Original image format |
| RAM | 512 MB | Minimal — it is a target, not a workstation |
| CPU cores | 1 | Single core sufficient |
| Storage | 1.93 GB (VMDK) | Pre-configured vulnerable disk |
| Adapter 1 | Host-Only (vboxnet0) | Lab network only |
| Internet access | None | Intentionally isolated |
| Boot order | Hard Disk first | Required for correct boot |
| PAE/NX | Enabled | Required by this kernel version |

---

## Vulnerable Services on Metasploitable 2

The following services are intentionally running with known vulnerabilities. This is the training attack surface:

| Port | Service | Version | Notable Vulnerability |
|---|---|---|---|
| 21 | FTP | vsftpd 2.3.4 | Backdoor command execution (CVE-2011-2523) |
| 22 | SSH | OpenSSH 4.7p1 | Outdated — multiple known CVEs |
| 23 | Telnet | Linux telnetd | Unencrypted — credentials in plaintext |
| 25 | SMTP | Postfix | Open relay potential |
| 80 | HTTP | Apache 2.2.8 | DVWA, Mutillidae hosted |
| 139/445 | SMB | Samba 3.0.20 | CVE-2007-2447 — username map script RCE |
| 1099 | Java RMI | GNU Classpath | Remote code execution |
| 1524 | Bindshell | Metasploitable | **Root shell — no auth required** |
| 2049 | NFS | — | World-readable shares |
| 3306 | MySQL | 5.0.51a | No root password set |
| 3632 | distccd | v1 (GCC 4.2.4) | CVE-2004-2687 — remote code execution |
| 5432 | PostgreSQL | 8.3.0 | Default credentials |
| 5900 | VNC | Protocol 3.3 | Default password: password |
| 6667 | IRC | UnrealIRCd | CVE-2010-2075 — backdoor |
| 8180 | HTTP | Apache Tomcat | Default manager credentials |

---

## Snapshot Strategy

Snapshots are taken at key points to enable instant rollback:

```
Clean Baseline (taken immediately after setup)
    │
    ├── PRJ-01 Complete (this project — verified lab)
    │
    ├── PRJ-02 Start (before running Python scanner)
    │
    └── ... (each project adds a snapshot layer)
```

**Restore procedure:**
1. Right-click VM in VirtualBox → Snapshots
2. Select the target snapshot
3. Click Restore → confirm
4. VM returns to that exact state in seconds

---

## Security Boundaries

```
INTERNET
    │
    │  ← VirtualBox NAT blocks all inbound
    │
[Kali eth0: 10.0.2.15] — can reach internet, cannot be reached
    │
    │  ← Host-Only network — no routing beyond this boundary
    │
[Lab: 192.168.56.0/24]
    │
    ├── [Kali eth1: 192.168.56.3]      ← can attack targets
    └── [Metasploitable: 192.168.56.2] ← can only talk to lab network
```

**Key security properties of this design:**
- Metasploitable cannot initiate any outbound connection to the internet
- No inbound connections can reach either VM from the internet
- The host iMac is not part of the attack network (it only provides the vboxnet0 gateway)
- Snapshots ensure any compromise of Metasploitable can be instantly reversed

---

## Files in This Repository

| File | Purpose |
|---|---|
| `README.md` | Project overview and results |
| `docs/ARCHITECTURE.md` | This file — technical deep dive |
| `docs/SETUP-GUIDE.md` | Reproducible setup instructions |
| `docs/TROUBLESHOOTING.md` | Issues encountered and solutions |
| `scans/nmap-initial-scan.txt` | Raw Nmap output |
| `configs/vm-settings.md` | VM configuration reference |
