# 🔧 Troubleshooting Log

Real issues encountered during setup and how they were resolved. This documents the actual debugging process — an important part of the learning experience.

---

## Issue 1 — VirtualBox kernel extension blocked on macOS Monterey

**Symptom:**
```
"Installation Failed" during VirtualBox installer
VMs would not start after installation
```

**Root cause:**
macOS Monterey's security system blocks third-party kernel extensions (kexts) by default. VirtualBox requires a kernel extension to manage virtualisation hardware.

**Resolution:**
```
System Preferences → Security & Privacy → General tab
→ "System software from Oracle America was blocked"
→ Click: Allow
→ Restart the Mac (mandatory)
```

**Key learning:** macOS security is layered. Applications can install but their kernel-level components require explicit user approval. This is the same security model used in enterprise endpoint protection.

---

## Issue 2 — Metasploitable VM failed to boot (missing OS error)

**Symptom:**
```
"The virtual machine failed to boot. That might be caused by 
a missing operating system or misconfigured boot order."
```

**Root cause:**
When creating the Metasploitable VM, VirtualBox created a new empty `.vdi` disk instead of using the downloaded `.vmdk` disk image. The VM was booting from an empty drive.

**Resolution:**
```
Settings → Storage
→ Remove the empty .vdi disk
→ Add existing disk → select Metasploitable.vmdk (1.93 GB)
→ Verify: Controller IDE → Metasploitable.vmdk shown
```

**Key learning:** Virtual disk formats (VDI, VMDK, VHD) are interchangeable containers. Attaching the wrong one — or an empty one — produces a boot failure identical to a hard drive with no OS installed.

---

## Issue 3 — Metasploitable kernel error: "features not present on CPU: 0:6"

**Symptom:**
```
Starting up...
This kernel requires the following features not present on the CPU: 0:6
Unable to boot - please use a kernel appropriate for your CPU.
```

**Root cause:**
Feature flag `0:6` refers to PAE (Physical Address Extension). Metasploitable 2's old Ubuntu 8.04 32-bit kernel requires PAE support, which VirtualBox disables by default for 32-bit VMs.

**Resolution:**
```
Settings → System → Processor tab
→ Enable PAE/NX: ☑ (check this box)
→ Click OK → restart VM
```

**Key learning:** Virtual CPUs expose configurable feature flags. Legacy operating systems often require specific CPU features that modern VMs disable by default. Understanding CPU feature bits is relevant to malware analysis and exploitation research.

---

## Issue 4 — Kali eth0 showing NO-CARRIER (no internet)

**Symptom:**
```bash
ip addr show
# eth0: NO-CARRIER, BROADCAST, MULTICAST, UP
# (no IP address on eth0)

ping google.com
# Temporary failure in name resolution
```

**Root cause:**
The VirtualBox "Virtual Cable Connected" was not active for the NAT adapter, causing eth0 to have no carrier signal. This can happen when network settings are not properly saved after VM creation.

**Resolution:**
```
From the running Kali VM window:
Devices (menu) → Network → Network Adapter 1 → ✅ Connected

Then in Kali terminal:
sudo systemctl restart NetworkManager
```

**Key learning:** Virtual NICs have a "cable connected" state just like physical NICs. A NIC showing UP but NO-CARRIER in Linux (`ip addr show`) always indicates a physical/virtual layer problem — the interface is configured but no signal is present. This is distinct from an interface that is DOWN (administratively disabled).

---

## Issue 5 — dhclient command not found on Kali 2026.1

**Symptom:**
```bash
sudo dhclient eth0
# sudo: dhclient: command not found
```

**Root cause:**
Modern Kali Linux uses NetworkManager (`nmcli`) as the primary network management tool. The `dhclient` utility from the older `isc-dhcp-client` package is not installed by default in 2026.x builds.

**Resolution:**
```bash
# Use nmcli instead:
sudo nmcli device connect eth0

# Or restart NetworkManager:
sudo systemctl restart NetworkManager

# Or fix DNS directly:
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

**Key learning:** Linux distributions evolve their default toolsets. Security professionals must adapt — knowing both the legacy (`ifconfig`, `dhclient`, `route`) and modern (`ip`, `nmcli`, `ss`) networking commands is important when working across different Linux versions and enterprise environments.

---

## Issue 6 — Host-only Adapter showing [DEPRECATED] in VirtualBox

**Symptom:**
```
Dropdown shows:
  Host-only Adapter [DEPRECATED]
  Host-only Network  ← newer option
```

**Root cause:**
VirtualBox 7.x introduced a new "Host-only Network" implementation that replaces the older "Host-only Adapter" mode. Both work, but the old one is deprecated and will eventually be removed.

**Resolution:**
Select **"Host-only Network"** (without the DEPRECATED label). Then select `vboxnet0` from the Name dropdown.

**Key learning:** Software deprecation cycles matter in security — deprecated APIs, protocols, and features often have known weaknesses and are targets for exploitation. Always use current implementations.

---

## Summary of Lessons Learned

| Issue Category | Real-World Parallel |
|---|---|
| Kernel extension approval | Endpoint Detection and Response (EDR) policy management |
| Boot from wrong disk | Forensic disk imaging and chain of custody |
| CPU feature flags | Malware evasion via CPUID checks |
| NO-CARRIER vs DOWN | Network troubleshooting in SOC environments |
| Deprecated APIs | Legacy system vulnerability surface |
| DNS resolution failure | DNS poisoning and resolution chain analysis |
