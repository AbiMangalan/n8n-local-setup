# n8n Local Setup Repository

This repository contains the configuration to set up and run a local, optimized **n8n** instance using Docker.

> [!NOTE]
> **For AI Coding Agents (e.g., Claude Code, Aider):** All commands in this guide are structured to be directly executable via PowerShell (for Windows steps) or Bash (for WSL2 steps). Silent CLI installers are preferred where possible.

---

## 🚀 Quick Start (For this Repository)

Once you have cloned this repository and completed the prerequisite installations (see below), you can start n8n by running:
```bash
docker compose up -d
```
The editor will be accessible at: **`http://localhost:5678`**

---

## 📋 System Prerequisites
Before beginning the setup, verify the following hardware configurations:
*   **Operating System:** Windows 10 (Build 19041+) or Windows 11.
*   **Hardware Virtualization:** Must be enabled in CPU/BIOS settings.
    *   *Agent check command:* Run `Get-CimInstance -ClassName Win32_Processor | Select-Object -Property VirtualizationFirmwareEnabled` in PowerShell.

---

## 🛠️ Phase 1: WSL 2 (Windows Subsystem for Linux) Setup

### 1. Install WSL 2
Run this command in an Administrator PowerShell session:
```powershell
wsl --install
```
*Note: A system reboot is required after this command completes. Once rebooted, the user must complete the Ubuntu UNIX username/password prompt.*

### 2. Optimize WSL 2 Resource Usage (`.wslconfig`)
To prevent WSL from consuming excessive host RAM, create the `.wslconfig` file in the Windows user profile folder.

**Agent/PowerShell commands to create the file:**
```powershell
$configContent = @"
[wsl2]
memory=8GB
processors=4
swap=4GB
autoMemoryReclaim=gradual
sparseVhd=true
localhostForwarding=true

[boot]
systemd=true
"@

Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value $configContent
```
Restart WSL to apply the configuration:
```powershell
wsl --shutdown
```

---

## 🐳 Phase 2: Installing Docker Desktop

To install Docker Desktop silently without manual UI downloads:

**Agent/PowerShell command (automated via WinGet):**
```powershell
winget install --id Docker.DockerDesktop -e --accept-package-agreements --accept-source-agreements
```

### Enable WSL 2 Integration
1. Open Docker Desktop.
2. Go to **Settings** (gear icon) -> **Resources** -> **WSL Integration**.
3. Toggle integration for your default distro (e.g., `Ubuntu`) and click **Apply & restart**.

---

## 📁 Phase 3: Cloning & Running n8n in WSL 2

Store files directly inside the WSL 2 Linux filesystem (e.g., `~/`) for optimal database performance and to prevent filesystem permission errors.

### 1. Clone the repository in WSL 2 (Bash terminal)
```bash
git clone git@github.com:AbiMangalan/n8n-local-setup.git ~/n8n
cd ~/n8n
```

### 2. Configure Environment Variables (Optional)
If you want to customize your timezone or secrets, edit the `docker-compose.yml` file:
```bash
nano docker-compose.yml
```
Adjust `GENERIC_TIMEZONE`, `TZ`, and `N8N_ENCRYPTION_KEY` as needed.

### 3. Launch n8n
Run the following command to pull and start the container:
```bash
docker compose up -d
```
The web editor will load at: **`http://localhost:5678`**

---

## 🏁 Phase 4: Ideal Post-Launch Configuration & GTM Workflow Setup

Once n8n is running, complete the following configuration steps:

### 1. Set Up the Owner Account
* Access `http://localhost:5678` and register the primary admin account to secure the editor.

### 2. Establish Credential Discipline
* Never hardcode API keys or credentials directly inside workflow nodes (e.g., HubSpot, Stripe, Slack).
* Use n8n’s native **Credentials** manager, which automatically encrypts them on disk using the `N8N_ENCRYPTION_KEY`.

### 3. Build a Global Error Trigger Workflow
* Create a separate workflow containing the **Error Trigger** node.
* Connect this node to your communication tool (e.g., Slack, Email) to alert you whenever any workflow fails.
* In your primary workflows, go to **Settings** (gear icon) and set **Error Workflow** to reference this error handler.

---

## 🔍 Troubleshooting Guide

| Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **`wsl --install` fails** | Virtualization disabled in UEFI/BIOS or Hyper-V conflicts. | Enable Virtualization in your motherboard settings. In Windows Features, ensure **Virtual Machine Platform** is checked. |
| **Docker Desktop won't start** | WSL integration not enabled. | Open Docker Desktop Settings -> Resources -> WSL Integration, toggle integration for Ubuntu, and restart. |
| **`EACCES: permission denied`** | Storing files in `/mnt/c/...` or custom bind mount ownership conflicts. | Use named volumes (`n8n_data:/home/node/.n8n`) as shown in the YAML file. |
| **System freezes / high RAM usage** | WSL 2 consuming all host memory. | Ensure you configured a `.wslconfig` file in your Windows user profile folder and ran `wsl --shutdown`. |
| **Webhook execution failing** | n8n `WEBHOOK_URL` is set to `localhost`, but external API cannot resolve it. | Set up a secure tunnel (e.g. Tailscale/Cloudflare) and update the `WEBHOOK_URL` environment variable to your public tunnel domain. |
