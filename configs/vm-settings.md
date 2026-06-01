# VM Configuration Reference

Quick reference for all VirtualBox settings used in this lab.

---

## Kali Linux — 8 GB Host Configuration

| Setting | Value |
|---|---|
| VM Name | kali-linux-2026.1-virtualbox-amd64 |
| OS Type | Debian (64-bit) |
| Base Memory | 2048 MB |
| Processors | 2 |
| Video Memory | 128 MB |
| Graphics Controller | VMSVGA |
| 3D Acceleration | Enabled |
| Adapter 1 | NAT |
| Adapter 2 | Host-only Network — vboxnet0 |
| Adapters 3-4 | Disabled |
| Storage | kali-linux-2026.1.vdi (~80 GB dynamic) |

## Kali Linux — 40 GB Host Configuration (after RAM upgrade)

| Setting | Value |
|---|---|
| Base Memory | **8192 MB** |
| Processors | **4** |
| Everything else | Same as above |

---

## Metasploitable 2

| Setting | Value |
|---|---|
| VM Name | metasploit2 |
| OS Type | Ubuntu (32-bit) |
| Base Memory | 512 MB |
| Processors | 1 |
| PAE/NX | **Enabled** (critical — VM won't boot without this) |
| Boot Order | Hard Disk first, Optical/Floppy disabled |
| Chipset | PIIX3 |
| Adapter 1 | Host-only Network — vboxnet0 |
| Adapters 2-4 | Disabled |
| Storage | Metasploitable.vmdk (1.93 GB) |
| Controller | IDE |

---

## Host-Only Network (vboxnet0)

| Setting | Value |
|---|---|
| Network Name | vboxnet0 |
| IPv4 Address | 192.168.56.1 |
| IPv4 Mask | 255.255.255.0 |
| DHCP Server | Enabled |
| DHCP Lower | 192.168.56.1 |
| DHCP Upper | 192.168.56.199 |

---

## IP Address Reference

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| iMac Host | vboxnet0 | 192.168.56.1 | Lab gateway |
| Kali Linux | eth0 (NAT) | 10.0.2.15 | Internet access |
| Kali Linux | eth1 (H-O) | 192.168.56.3 | Lab network |
| Metasploitable | eth0 (H-O) | 192.168.56.2 | Target IP |

---

## Snapshot Reference

| Snapshot Name | VM | Date | Description |
|---|---|---|---|
| Clean Baseline | Kali | 2026-05-31 | Fresh install, all tests passed |
| Clean Baseline | Metasploitable | 2026-05-31 | Fresh, isolated, IP verified |
