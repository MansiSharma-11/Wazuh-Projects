# Wazuh Home Lab: SIEM and File Integrity Monitoring

A beginner-friendly home lab that builds a free, open-source SIEM using **Wazuh**. An Ubuntu VM in VirtualBox runs the Wazuh server, and a Windows PC runs the agent with **real-time file integrity monitoring (FIM)** on a test folder.

![Wazuh](https://img.shields.io/badge/Wazuh-4.12-blue)
![Platform](https://img.shields.io/badge/Manager-Ubuntu%20Server-orange)
![Agent](https://img.shields.io/badge/Agent-Windows-0078D6)
![License](https://img.shields.io/badge/License-MIT-green)

![Banner](Images/banner.png)

**Read the full write-up:** [Medium](https://medium.com/@mansisharmasidd2/i-built-my-own-siem-with-wazuh-heres-how-you-can-too-1fccbae9d769)

**Skills demonstrated:** SIEM deployment, Wazuh manager and agent setup, file integrity monitoring, log analysis basics, VirtualBox networking, troubleshooting, technical documentation

> **Credit:** this lab is based on the guide and video by Royden Rebello (The Social Dork) ([watch here](https://youtu.be/QT81wcuoRFY)). This repository documents my own build, with extra fixes and troubleshooting notes.

---

## Table of Contents

1. [Overview](#overview)
2. [Lab Architecture](#lab-architecture)
3. [Prerequisites](#prerequisites)
4. [Installing the Wazuh Manager](#installing-the-wazuh-manager-ubuntu)
5. [Accessing the Dashboard](#accessing-the-wazuh-dashboard)
6. [Installing the Wazuh Agent](#installing-the-wazuh-agent-windows)
7. [Registering the Agent](#registering-the-agent-with-the-manager)
8. [File Integrity Monitoring](#file-integrity-monitoring-on-windows)
9. [Verifying the Setup](#verifying-the-setup)
10. [Troubleshooting](#troubleshooting)
11. [Next Steps](#next-steps)
12. [References and Credits](#references-and-credits)

---

## Overview

Wazuh is a free, open-source security platform that offers:

- Log analysis
- File integrity monitoring
- Intrusion detection
- Vulnerability detection
- Real-time alerting

This project walks through a basic setup for learning and experimentation. By the end, you will see alerts on a live dashboard whenever a file in a watched folder is created, modified or deleted.

---

## Lab Architecture

| Component | Host | Role |
|-----------|------|------|
| Wazuh manager (with indexer and dashboard) | Ubuntu Server in VirtualBox | Collects, analyzes and stores data from agents |
| Wazuh agent | Windows PC (host machine) | Sends logs and system events to the manager |

![Lab Diagram](Images/wazuh-lab-diagram.png)


**Network configuration:** set the VM's network adapter to **Bridged Adapter** in VirtualBox (VM Settings, then Network). This places the Ubuntu server on the same network as the Windows host so the two can reach each other.

---

## Prerequisites

- Windows PC with administrator rights
- [VirtualBox](https://www.virtualbox.org/) installed
- Ubuntu Server 20.04 or newer in VirtualBox with bridged networking (24.04 LTS recommended)
- Ubuntu VM resources: at least **2 CPUs, 4 GB RAM and 30 to 50 GB of disk**
- Internet access on the Ubuntu VM
- Basic comfort with the terminal

### Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 1514 | TCP | Agent sending events to the manager |
| 1515 | TCP | Agent registration |
| 443 | TCP | Opening the dashboard in a browser |

### Versions

The agent must be the **same version as the manager, or older, never newer**. This lab uses **4.12** for both. Check the [Wazuh installation guide](https://documentation.wazuh.com/current/installation-guide/index.html) for the current release and adjust the URLs below if needed.

---

## Installing the Wazuh Manager (Ubuntu)

Run these steps on the Ubuntu VM.

### 1. Update the system and note the IP address

```bash
sudo apt update && sudo apt upgrade -y
ip a
```

### 2. Download and run the installer

```bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

- `-a` installs all components on one machine (manager, indexer and dashboard).
- `-i` (optional) tells the script to **ignore the minimum hardware check**. Use it only as a last resort, because a VM that is too small may still run slowly.

The install takes about 10 to 15 minutes.

### 3. Save your credentials

At the end, the installer prints an admin username and password. Copy them somewhere safe straight away.

---

## Accessing the Wazuh Dashboard

Ubuntu Server has no browser, so open the dashboard from the Windows PC:

1. Go to `https://<ubuntu-vm-ip>`
2. Accept the browser warning (the certificate is self-signed)
3. Log in with the credentials from the installer

Check that the services are running:

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
```

All three should show **active (running)**.

---

## Installing the Wazuh Agent (Windows)

1. Download the Wazuh agent MSI for Windows from the [Wazuh package list](https://documentation.wazuh.com/current/installation-guide/packages-list.html). Choose the version that **matches your manager**.
2. Run the MSI as administrator using the default settings.

---

## Registering the Agent with the Manager

### 1. Generate the agent key (Ubuntu)

```bash
sudo /var/ossec/bin/manage_agents
```

1. Press **A** to add an agent
2. Enter a name, for example `WindowsHost`
3. For the IP address, type `any` (or leave it blank)
4. Confirm with **y**
5. Press **E**, enter the agent ID (usually `001`), and copy the key

### 2. Apply the key (Windows)

1. Open **Wazuh Agent Manager** from the Start menu
2. Enter the Ubuntu VM's IP address in the **Manager IP** field
3. Paste the key into the **Authentication key** field
4. Click **Save**
5. Go to **Manage, then Restart**

In the dashboard, open **Agents**. The Windows machine should show as **Active** within a few seconds.

---

## File Integrity Monitoring on Windows

Wazuh's `syscheck` module watches files and folders and reports any change.

### 1. Create a folder to monitor

For example: `C:\Users\YourName\Test`

### 2. Edit the agent configuration

Open Notepad **as administrator** (otherwise it will not let you save) and open:

```
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Find the `<syscheck>` section and add this line **inside it**:

```xml
<syscheck>
  <directories realtime="yes">C:\Users\YourName\Test</directories>
</syscheck>
```

Replace `YourName` with your real Windows username. There will already be other `<directories>` lines, so add yours next to them.

### 3. Restart the agent

From PowerShell as administrator:

```powershell
Restart-Service -Name WazuhSvc
```

Or use **Manage, then Restart** in the Wazuh Agent Manager window.

---

## Verifying the Setup

1. Open the Wazuh dashboard in your browser
2. Go to **Agents** and confirm the Windows agent is **Active**
3. Open the **Integrity Monitoring (FIM)** module for that agent
4. In your `Test` folder, wait a few seconds between each action: create a text file, edit and save it, then delete it
5. Refresh the dashboard. You should see **File added**, **File modified** and **File deleted** events (rules 554, 550 and 553)

---
<!--
## Screenshots

Add your own screenshots to an `images/` folder and reference them here.

| Step | Screenshot |
|------|------------|
| VirtualBox bridged adapter | `images/01-bridged-adapter.png` |
| Installer finished | `images/02-installer.png` |
| Dashboard login | `images/03-dashboard.png` |
| Agent showing Active | `images/04-agent-active.png` |
| FIM alerts | `images/05-fim-alerts.png` |

---
-->

## Troubleshooting

**The dashboard says it is not ready.** Wait a minute and refresh. If it is still stuck:

```bash
sudo systemctl restart wazuh-indexer wazuh-manager wazuh-dashboard
```

**The agent shows Disconnected or Never connected.**

1. Check the manager IP in the Agent Manager window
2. Make sure the agent version is the same as or older than the manager
3. Test the port from PowerShell:
   ```powershell
   Test-NetConnection <ubuntu-vm-ip> -Port 1514
   ```
   If it says `False`, check `ufw` on Ubuntu and Windows Firewall
4. Read the agent log at `C:\Program Files (x86)\ossec-agent\ossec.log`

If `ufw` is enabled on Ubuntu, allow the required ports:

```bash
sudo ufw allow 1514/tcp
sudo ufw allow 1515/tcp
sudo ufw allow 443/tcp
```

**The agent will not start after editing `ossec.conf`.** There is probably an XML typo, such as a missing `>` or a line outside `<syscheck>`. Check `ossec.log` for the exact error, fix it and restart.

**No file alerts appear.** Check that the folder path is spelled exactly right, the line is inside `<syscheck>`, and the agent was restarted. Then try a fresh file and wait 10 to 20 seconds.

---

## What I Learned

- A SIEM is about connecting events, not just collecting logs
- Wazuh's manager, indexer and dashboard can all run on one VM
- Network settings, ports and version mismatches cause more problems than the software itself
- Seeing an alert appear seconds after changing a file made FIM much easier to understand

---

## Next Steps

- Add a second agent, such as a Linux machine
- Write a custom rule or monitor more folders
- Turn on vulnerability detection

---

## References and Credits

- [Wazuh documentation](https://documentation.wazuh.com)
- [Oracle VirtualBox documentation](https://www.virtualbox.org/wiki/Documentation)
- Original lab guide and video by **Royden Rebello (The Social Dork)**: [YouTube lab video](https://youtu.be/QT81wcuoRFY)

This repository documents my own run-through of the lab, with additional notes and corrections.

---

## License

This project is released under the [MIT License](LICENSE). Wazuh is a separate project with its own license. See the Wazuh repository for details.