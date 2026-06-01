# n8n Local Setup Repository

This repository contains the configuration to set up and run a local, optimized **n8n** instance using Docker.

---

## 🚀 Quick Start (For this Repository)

Once you have cloned this repository and completed the pre-requisite installations (see below), you can start n8n by running:
```bash
docker compose up -d
```
The editor will be accessible at: **`http://localhost:5678`**

---

## 📋 System Prerequisites
Before beginning the setup, verify the following hardware configurations:
*   **Operating System:** Windows 10 (Build 19041+) or Windows 11.
*   **Hardware Virtualization:** Must be enabled in your CPU/BIOS settings.
    *   *To Verify:* Open Task Manager (`Ctrl + Shift + Esc`), click the **Performance** tab -> **CPU**, and confirm **Virtualization: Enabled** is shown.

---

## 🛠️ Phase 1: WSL 2 (Windows Subsystem for Linux) Setup

Docker Desktop relies on WSL 2 to host Linux-based containers natively. We will install WSL 2 and optimize its resource consumption so Windows does not experience performance degradation.

### 1. Install WSL 2
1. Search for **PowerShell** in the Windows Start menu, right-click, and select **Run as Administrator**.
2. Run the installation command:
   ```powershell
   wsl --install
   ```
3. **Restart the computer.**
4. After restarting, a Linux console (usually Ubuntu) will launch automatically. Enter a **username** and **password** of your choice to complete the installation.

### 2. Optimize WSL 2 Resource Usage (`.wslconfig`)
By default, WSL 2 can consume up to 50% of your system RAM. To prevent your Windows host from lagging, we will create a configuration file to cap resource usage.

1. Open PowerShell and run the following command to create/open your WSL config file:
   ```powershell
   notepad "$env:USERPROFILE\.wslconfig"
   ```
2. Paste the following configuration, adjusting the memory cap based on your system (e.g., set `memory=4GB` if your PC has 8GB RAM, or `memory=8GB` if it has 16GB+ RAM):
   ```ini
   [wsl2]
   # Limit memory and CPU core usage
   memory=8GB
   processors=4
   swap=4GB

   # Enable automatic memory reclamation
   autoMemoryReclaim=gradual
   sparseVhd=true
   localhostForwarding=true

   [boot]
   # Enable systemd for native service management
   systemd=true
   ```
3. Save the file and close Notepad.
4. Restart WSL to apply the changes by running this in PowerShell:
   ```powershell
   wsl --shutdown
   ```

---

## 🐳 Phase 2: Installing Docker Desktop

Docker Desktop manages the n8n application environment.

1. Download the installer from the official portal: [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/).
2. Run `Docker Desktop Installer.exe`.
3. **Important:** Ensure the checkbox for **"Use WSL 2 instead of Hyper-V (recommended)"** is checked.
4. Follow the installer prompts and click **Close and restart** if prompted.
5. Launch Docker Desktop and accept the subscription agreement.
6. Open **Settings** (gear icon in the top right) -> **Resources** -> **WSL Integration**.
7. Ensure **"Enable integration with my default WSL distro"** is checked. Turn on the toggle for your specific distribution (e.g., `Ubuntu`).
8. Click **Apply & restart**.
9. In a fresh command line, verify the installation:
   ```powershell
   docker compose version
   ```

---

## 📁 Phase 3: Cloning & Running n8n in WSL 2

We will store our files directly inside the WSL 2 filesystem (e.g., `/home/username/`) instead of Windows paths (`C:\`) to eliminate file access latency and permission issues.

### 1. Create the Directory and Clone
Open your Ubuntu/WSL terminal and run:
```bash
git clone <your-github-repo-url> ~/n8n
cd ~/n8n
```

### 2. Configure environment variables (Optional)
If you want to customize your timezone or secrets, edit the `docker-compose.yml` file:
```bash
nano docker-compose.yml
```
Adjust the `GENERIC_TIMEZONE` or the `N8N_ENCRYPTION_KEY` variables as needed.

### 3. Launch n8n
Run the following command to pull n8n and launch it in the background:
```bash
docker compose up -d
```
You can now access n8n at: **`http://localhost:5678`**

---

## 🏁 Phase 4: Ideal Post-Launch Configuration & GTM Workflow Setup

Once n8n is running, perform the following setup steps to make the instance production-ready and optimize the learning environment:

### 1. Set Up the Owner Account
* On first load, n8n will prompt you to register an Owner Account.
* Use a strong password. This secures your workflows and credentials from unauthorized local access.

### 2. Establish Credential Discipline
* **Never Hardcode Keys:** GTM integrations involve HubSpot, Stripe, Salesforce, Slack, etc. Never hardcode API keys or OAuth secrets in HTTP Request nodes.
* **Use Credentials Section:** Always use n8n’s native **Credentials** manager. This encrypts credentials on disk using the `N8N_ENCRYPTION_KEY` configured in your docker-compose file.

### 3. Build a Global Error Trigger Workflow
RevOps operations depend on zero-downtime automation. If a sync fails, you need to know immediately.
* **Action:** Create a separate workflow containing the **Error Trigger** node.
* **Logic:** Connect this node to a **Slack** or **Email** node to ping you whenever any workflow fails.
* **Configuration:** Go to your main workflows, open their settings (top right gear icon), and set **Error Workflow** to reference this error-handling workflow.

---

## 🔍 Troubleshooting Guide

| Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **`wsl --install` fails** | Virtualization disabled in UEFI/BIOS or Hyper-V conflicts. | Enable Virtualization in your motherboard settings. In Windows Features, ensure **Virtual Machine Platform** is checked. |
| **Docker Desktop won't start** | WSL integration not enabled. | Open Docker Desktop Settings -> Resources -> WSL Integration, toggle integration for Ubuntu, and restart. |
| **`EACCES: permission denied`** | Storing files in `/mnt/c/...` or custom bind mount ownership conflicts. | Use named volumes (`n8n_data:/home/node/.n8n`) as shown in the YAML file. |
| **System freezes / high RAM usage** | WSL 2 consuming all host memory. | Ensure you configured a `.wslconfig` file in your Windows user profile folder and ran `wsl --shutdown`. |
| **Webhook execution failing** | n8n `WEBHOOK_URL` is set to `localhost`, but external API cannot resolve it. | Set up a secure tunnel (e.g. Tailscale/Cloudflare) and update the `WEBHOOK_URL` environment variable to your public tunnel domain. |
