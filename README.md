> Deploying a full Wazuh SIEM stack on Ubuntu 26.04 (VMware) with a 
> Windows 11 agent and real-time File Integrity Monitoring — including 
> complete troubleshooting documentation for Wazuh 4.14.5.

---

## Overview

Wazuh is a free, open-source SIEM (Security Information and Event 
Management) platform used by organisations globally for log analysis, 
real-time alerting, intrusion detection, vulnerability detection, and 
File Integrity Monitoring.

This project builds a complete Wazuh home lab environment from scratch, 
replicating the architecture used in real Security Operations Centre 
(SOC) environments — a centralised manager collecting and analysing 
security events from monitored endpoints across a network.

---

## Lab Architecture

| Component | Host | Role |
|---|---|---|
| Wazuh Manager + Dashboard | Ubuntu 26.04 (VMware) | Collects, analyses, and stores security events from agents |
| Wazuh Agent | Windows 11 (host machine) | Sends logs and system events to the manager |

**Network:** VMware Bridged Adapter — places the Ubuntu VM on the same 
local network as the Windows host for direct communication.

---

## Prerequisites

- VMware Workstation installed
- Ubuntu 26.04 VM — minimum 40GB virtual disk recommended
- Internet access on the Ubuntu VM
- Administrative access on the Windows host
- Basic familiarity with Linux terminal

---

## Installation

### Step 1 — Add the Wazuh GPG Key

Run as a single unbroken line:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg \
--dearmor -o /usr/share/keyrings/wazuh-archive-keyring.gpg
```

### Step 2 — Download and Run the Installation Script

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && \
sudo bash ./wazuh-install.sh -a -i
```

| Flag | Purpose |
|---|---|
| -a | Installs all components: indexer, manager, dashboard |
| -i | Bypasses minimum hardware check (required for home lab VMs) |

> **Note:** Installation takes 10–20 minutes. The admin credentials 
> are printed at the end of the output — copy them immediately.

### Step 3 — Access the Dashboard

```bash
ip a    # get your Ubuntu VM's IP address
```

Then open a browser and navigate to: https://<ubuntu-vm-ip>

Accept the self-signed certificate warning and log in with the 
credentials from the install output.

<img width="1860" height="842" alt="Screenshot 2026-07-06 140901" src="https://github.com/user-attachments/assets/4010e64d-140d-4ed9-82bf-1ffeeceffa1c" />

---

## Connecting the Windows Agent

1. Download the Wazuh Agent MSI from the official Wazuh documentation
2. Install using default settings on the Windows machine
3. On the Ubuntu VM, generate an agent key:

```bash
sudo /var/ossec/bin/manage_agents
```

- Select **A** to add agent
- Assign a name (e.g. WindowsHost)
- Select **E** to extract the key
- Copy the key output

4. Open the Wazuh Agent Manager GUI on Windows
5. Paste the key and enter the manager's IP address
6. Save and restart the agent service

The agent will appear in the Wazuh dashboard under **Agents** 
with status **Active**.

---

## File Integrity Monitoring (FIM)

Wazuh uses its Syscheck module to monitor files and folders in 
real time — detecting creates, modifications, and deletions.

### Configuration

Open the agent config file on Windows: C:\Program Files (x86)\ossec-agent\ossec.conf

Add inside the `<syscheck>` block:
```xml
<directories realtime="yes">C:\Users\YourUsername\Test</directories>
```

Restart the Wazuh agent service to apply.

### Verification

1. Open the Wazuh Dashboard
2. Navigate to **Agents** → confirm status is **Active**
3. Go to **Integrity Monitoring**
4. Create, modify, or delete a file in the monitored folder
5. Alerts appear within seconds showing filename, change type, 
   timestamp, user account, and file hashes before and after

<img width="1866" height="695" alt="Screenshot 2026-07-06 140710" src="https://github.com/user-attachments/assets/41a9383b-bcc7-4966-9bd5-9c44126fbea9" />

<img width="1858" height="698" alt="Screenshot 2026-07-06 140458" src="https://github.com/user-attachments/assets/c6ef3d8e-c5a3-46d8-8d7b-217bc85897e6" />

---

## Troubleshooting Log

All errors encountered during installation and their fixes:

### 1. GPG Command Split Across Two Lines
**Error:** `gpg: missing argument for option "-o"`  
**Cause:** PDF guide wrapped the command across two lines  
**Fix:** Run the entire command as a single unbroken line

---

### 2. No Space Left on Device
**Error:** `write (28: No space left on device)` during dashboard download  
**Cause:** 20GB VM disk too small for full stack. Dashboard package 
retried multiple times, filling remaining disk entirely  
**Fix:** Expand VM disk to 40GB in VMware, then extend partition live:

```bash
sudo growpart /dev/sda 2
sudo resize2fs /dev/sda2
df -h /    # confirm ~40G available
```

---

### 3. Broken dpkg Package State (exit 127)
**Error:** `old wazuh-manager package prerm subprocess failed with exit status 127`  
**Cause:** prerm script referenced `/var/ossec/bin/wazuh-control` 
which no longer existed after partial install  
**Fix:** Replace broken maintainer scripts with no-ops before purging:

```bash
sudo sh -c 'printf "#!/bin/sh\nexit 0\n" \
> /var/lib/dpkg/info/wazuh-manager.prerm'

sudo sh -c 'printf "#!/bin/sh\nexit 0\n" \
> /var/lib/dpkg/info/wazuh-manager.postrm'

sudo apt-get remove --purge -y wazuh-manager
```

---

### 4. Orphaned Processes Holding Ports 1515 and 55000
**Error:** `Port 1515 is being used by another process`  
**Cause:** wazuh-authd and REST API processes survived service 
stop and blocked reinstallation  
**Fix:** Identify and kill directly:

```bash
sudo ss -tlnp | grep -E '1515|55000'
sudo kill -9 <PID1> <PID2>
```

---

### 5. apt Aborting Multi-Package Removal
**Error:** `E: Unable to locate package wazuh-indexer`  
**Cause:** One missing package caused apt to abort the entire command  
**Fix:** Remove packages individually rather than in a single command

---

### 6. Outdated Installation Commands
**Cause:** Original guide referenced Wazuh 4.12 — outdated  
**Fix:** Use `4.14` in the script URL and add `-i` flag:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && \
sudo bash ./wazuh-install.sh -a -i
```

---

## Key Learnings

- **Always read the full log** — `/var/log/wazuh-install.log` contains 
  the actual error; the terminal output is just a summary
- **Allocate disk generously** — full Wazuh stack needs ~3–4GB installed 
  plus download headroom; 40GB minimum for a home lab
- **Broken dpkg state is recoverable** — dpkg --configure -a, 
  neutralising maintainer scripts, and apt-get remove --purge are 
  the toolkit for stuck packages
- **systemctl stop ≠ killing all processes** — always verify with 
  ss -tlnp after stopping a security service
- **Troubleshooting is the learning** — every error taught something 
  about Linux internals that no textbook covers

---

## Tools & Technologies

| Category | Tools |
|---|---|
| SIEM Platform | Wazuh 4.14.5 |
| Operating System | Ubuntu 26.04, Windows 11 |
| Virtualisation | VMware Workstation |
| Linux Tools | apt/dpkg, systemd, growpart, resize2fs, ss |
| Monitoring | Syscheck / FIM |
| Scripting | Bash |

---

*Part of an ongoing cybersecurity home lab portfolio.*
