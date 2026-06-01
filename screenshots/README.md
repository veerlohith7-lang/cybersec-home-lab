# Screenshots

Add your lab screenshots here. Recommended screenshots to capture:

## Required for portfolio
- [ ] `virtualbox-lab-overview.png` — VirtualBox Manager showing both VMs running
- [ ] `kali-desktop.png` — Kali Linux desktop after first login
- [ ] `metasploitable-login.png` — Metasploitable boot and login screen
- [ ] `nmap-scan-results.png` — Full nmap -sV output in Kali terminal
- [ ] `ping-tests.png` — All 3 ping tests (lab, internet, isolation)
- [ ] `metasploitable-web.png` — DVWA landing page in Kali Firefox

## How to take screenshots in Kali
```bash
# Full screen screenshot
scrot ~/Desktop/screenshot.png

# Active window only
scrot -u ~/Desktop/window.png
```

Then copy from Kali to your Mac:
Use VirtualBox shared folders or drag from the Kali desktop.

## Naming convention
Use descriptive lowercase names with hyphens:
- `prj01-nmap-scan.png`
- `prj01-ping-verification.png`
- `prj01-lab-topology.png`
