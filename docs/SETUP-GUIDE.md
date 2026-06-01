# 📖 Setup Guide — Reproducing This Lab

This guide documents the exact steps used to build this lab. Follow these steps to reproduce it on any Intel Mac running macOS Monterey or later.

---

## Prerequisites

| Requirement | Minimum | Recommended |
|---|---|---|
| RAM | 8 GB | 16 GB+ |
| Free Storage | 80 GB | 120 GB+ |
| CPU | Intel x86_64 | Intel x86_64 |
| macOS | Monterey 12.x | Monterey 12.7.6 |
| VirtualBox | 7.0+ | Latest stable |

**Verify virtualisation is enabled:**
```bash
sysctl -a | grep machdep.cpu.features | grep VMX
```
Output must contain `VMX`. If not, enable VT-x in BIOS.

---

## Step 1 — Install VirtualBox

1. Download from **virtualbox.org/wiki/Downloads** → select **"macOS / Intel hosts"**
2. Download the **Extension Pack** (same version number)
3. Run the `.pkg` installer
4. Go to **System Preferences → Security & Privacy → General**
5. Click **Allow** next to "Oracle America" (Monterey-specific step)
6. **Restart the Mac** — mandatory before VirtualBox will work
7. Open VirtualBox → File → Tools → Extension Pack Manager → Install the Extension Pack

---

## Step 2 — Create Host-Only Network

```
VirtualBox → File → Tools → Network Manager
  → Host-only Networks tab
    → Click + to create vboxnet0
      → IPv4: 192.168.56.1
      → Mask: 255.255.255.0
      → DHCP: Enabled
        → Lower: 192.168.56.1
        → Upper: 192.168.56.199
```

---

## Step 3 — Set Up Kali Linux

**Download:**
- Go to kali.org/get-kali/#kali-virtual-machines
- Select the **VirtualBox AMD64** image
- Extract the `.7z` using The Unarchiver
- Move folder to `~/Documents/VMs/Kali/`

**Import:**
- Double-click the `.vbox` file
- VirtualBox auto-registers the VM

**Configure settings:**

| Setting | 8 GB RAM Host | 16 GB+ RAM Host |
|---|---|---|
| Base Memory | 2048 MB | 8192 MB |
| Processors | 2 | 4 |
| Video Memory | 128 MB | 128 MB |
| Adapter 1 | NAT | NAT |
| Adapter 2 | Host-Only (vboxnet0) | Host-Only (vboxnet0) |

---

## Step 4 — Set Up Metasploitable 2

**Download:**
- Go to sourceforge.net/projects/metasploitable/files/Metasploitable2/
- Extract the `.zip` — locate `Metasploitable.vmdk` (1.93 GB)
- Move folder to `~/Documents/VMs/Metasploit2/`

**Create VM in VirtualBox:**
```
Name:     Metasploitable2
Type:     Linux
Version:  Ubuntu (32-bit)   ← MUST be 32-bit
RAM:      512 MB
Disk:     Use existing → select Metasploitable.vmdk
```

**Critical settings:**
```
System → Motherboard → Boot Order:
  ☑ Hard Disk  (first)
  ☐ Optical
  ☐ Floppy

System → Processor → Enable PAE/NX: ☑  ← required or VM won't boot

Network → Adapter 1: Host-Only (vboxnet0)
Network → Adapters 2,3,4: Disabled
```

---

## Step 5 — Verification Tests

Start Metasploitable → login (`msfadmin`/`msfadmin`) → find IP:
```bash
ifconfig eth0
# Note the inet addr — e.g. 192.168.56.2
```

Start Kali → login (`kali`/`kali`) → run all tests:

```bash
# Test 1: Lab connectivity
ping -c 4 192.168.56.2
# Expected: 0% packet loss ✅

# Test 2: Internet access
ping -c 4 google.com
# Expected: 0% packet loss ✅

# Test 4: Service discovery
nmap -sV 192.168.56.2
# Expected: 20+ open ports ✅
```

From Metasploitable terminal:
```bash
# Test 3: Isolation check
ping -c 4 google.com
# Expected: Network unreachable ✅
```

---

## Step 6 — Take Snapshots

With both VMs verified and running cleanly:

```
Right-click Kali → Snapshots → Take
  Name: Clean Baseline — [date]
  Description: All 5 tests passed. Networking verified.

Right-click Metasploitable → Snapshots → Take
  Name: Clean Baseline — [date]
  Description: IP: 192.168.56.2. Internet blocked. Verified.
```

**Rule: Snapshot before every experiment. Revert after.**

---

## Common Issues

| Issue | Cause | Fix |
|---|---|---|
| Kernel extension blocked | macOS Monterey security | System Preferences → Security → Allow Oracle → Restart |
| Metasploitable won't boot | Wrong boot order | Settings → System → Boot Order → Hard Disk first |
| `0:6` kernel error | PAE/NX disabled | Settings → System → Processor → Enable PAE/NX |
| eth0 NO-CARRIER on Kali | Virtual cable disconnected | Devices → Network → Connect Adapter 1 |
| dhclient not found | Kali uses nmcli | Use `sudo nmcli device connect eth0` instead |
| 192.168.56.255 invalid | Broadcast address | Use actual VM IP (e.g. 192.168.56.2) |
