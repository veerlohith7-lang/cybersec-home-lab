# 🚀 Git Upload Guide — Step by Step

Exact commands to upload this entire project to GitHub from your Mac.

---

## Part 1 — Create the GitHub Repository

1. Go to **github.com** and log into Lohith's account
2. Click the **+** button (top right) → **New repository**
3. Fill in:
   ```
   Repository name:  cybersec-home-lab
   Description:      Isolated virtual cybersecurity lab — Kali Linux + Metasploitable 2 | PRJ-01
   Visibility:       ✅ Public  (recruiters and internship reviewers must be able to see it)
   Initialize:       ☐ Do NOT check "Add a README" (we have our own)
   ```
4. Click **Create repository**
5. Copy the repository URL shown — it will look like:
   ```
   https://github.com/lohith-username/cybersec-home-lab.git
   ```

---

## Part 2 — Set Up Git on the Mac

Open **Terminal** on the iMac (Spotlight → Terminal):

**Install Git if not already installed:**
```bash
git --version
```
If you see a version number, Git is installed. If prompted to install Xcode Command Line Tools, click Install.

**Configure Git with Lohith's details:**
```bash
git config --global user.name "Lohith"
git config --global user.email "lohith@email.com"
```
Replace with his actual name and GitHub email address.

---

## Part 3 — Create and Upload the Repository

**Navigate to where you want to keep the project folder:**
```bash
cd ~/Documents
```

**Create the project folder and enter it:**
```bash
mkdir cybersec-home-lab
cd cybersec-home-lab
```

**Copy all the documentation files into this folder** from wherever you saved them.

The folder structure should look like this:
```
cybersec-home-lab/
├── README.md
├── .gitignore
├── docs/
│   ├── ARCHITECTURE.md
│   ├── SETUP-GUIDE.md
│   └── TROUBLESHOOTING.md
├── scans/
│   └── nmap-initial-scan.txt
├── configs/
│   └── vm-settings.md
└── screenshots/
    └── README.md
```

**Initialise the Git repository:**
```bash
git init
```

**Add all files:**
```bash
git add .
```

**Verify what will be committed:**
```bash
git status
```
You should see all the files listed in green.

**Create the first commit:**
```bash
git commit -m "PRJ-01: Complete cybersecurity home lab setup

- Kali Linux 2026.1 + Metasploitable 2 on VirtualBox
- Isolated Host-Only network (192.168.56.0/24)
- All 5 verification tests passing
- Nmap initial reconnaissance scan documented
- Full architecture, setup guide, and troubleshooting docs
- 23 vulnerable services identified on target

Skills: Virtualisation, Network segmentation, Nmap, Linux"
```

**Connect to your GitHub repository:**
```bash
git remote add origin https://github.com/lohith-username/cybersec-home-lab.git
```
Replace `lohith-username` with his actual GitHub username.

**Push to GitHub:**
```bash
git branch -M main
git push -u origin main
```

GitHub will ask for credentials. Use his GitHub username and a **Personal Access Token** (not password — GitHub no longer accepts passwords).

---

## How to Create a Personal Access Token

1. Go to **github.com → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)**
2. Click **Generate new token (classic)**
3. Name it: `iMac Lab Upload`
4. Expiration: 90 days
5. Scopes: tick **repo** (full control of repositories)
6. Click **Generate token**
7. **Copy the token immediately** — you cannot see it again
8. Use this token as the password when Git asks

---

## Part 4 — Add Screenshots

After taking screenshots (from the Kali terminal or VirtualBox window), add them:

```bash
# Copy screenshots into the folder
cp ~/Desktop/nmap-scan.png ~/Documents/cybersec-home-lab/screenshots/

# Add and commit
cd ~/Documents/cybersec-home-lab
git add screenshots/
git commit -m "Add lab verification screenshots - nmap scan, ping tests, VM overview"
git push
```

---

## Part 5 — Future Updates (for PRJ-02, PRJ-03, etc.)

After completing each new project, update the GitHub repo:

```bash
cd ~/Documents/cybersec-home-lab

# After making any changes or adding files:
git add .
git commit -m "PRJ-02: Python port scanner - scans Metasploitable, finds 23 open ports"
git push
```

---

## Part 6 — LinkedIn Post Template

Once uploaded, share on LinkedIn:

```
🛡️ Just completed my first cybersecurity portfolio project!

PRJ-01: Built a fully isolated virtual security lab from scratch.

🔧 What I built:
• Kali Linux + Metasploitable 2 on VirtualBox
• Private isolated network (192.168.56.0/24)
• Attacker VM with internet + isolated target with no internet
• Ran first Nmap scan — discovered 23 vulnerable services

📚 What I learned:
• Virtualisation and network segmentation
• VirtualBox networking (NAT vs Host-Only)
• Nmap service fingerprinting
• Why network isolation matters in security architecture

🔗 Full documentation and architecture on GitHub: [link]

#CyberSecurity #EthicalHacking #GMU #Kali #Nmap #HomeLabLife
```

---

## Verify It Worked

After pushing, go to:
```
github.com/lohith-username/cybersec-home-lab
```

You should see:
- ✅ README.md displayed with badges and architecture diagram
- ✅ docs/ folder with all documentation
- ✅ scans/ folder with nmap output
- ✅ configs/ folder with VM settings
- ✅ .gitignore protecting sensitive files

This repository is now a permanent, shareable portfolio piece that demonstrates real security engineering work to internship recruiters.
