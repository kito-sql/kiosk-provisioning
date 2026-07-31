# 🍓 DietPi OS Clean Setup & Headless Configuration Guide

This guide walks you step-by-step through downloading, flashing, and headlessly pre-configuring a fresh **DietPi OS** image with automatic Wi-Fi connection, OpenSSH server, and non-interactive first-boot setup for the ScreenFlex Kiosk system.

---

## 📑 Table of Contents
1. [Download DietPi OS Image](#1-download-dietpi-os-image)
2. [Flash to MicroSD Card or NVMe Drive](#2-flash-to-microsd-card-or-nvme-drive)
3. [Headless Wi-Fi & OpenSSH Pre-Configuration](#3-headless-wi-fi--openssh-pre-configuration)
4. [First Boot & Automated Initial Setup](#4-first-boot--automated-initial-setup)
5. [Connecting & Deploying Ansible](#5-connecting--deploying-ansible)
6. [Updating an Existing Installation](#6-updating-an-existing-installation)

---

## 1. Download DietPi OS Image

1. Visit the official DietPi download page: [dietpi.com/downloads](https://dietpi.com/)
2. Select your Raspberry Pi hardware variant:
   - **Raspberry Pi 4 / 4B / Compute Module 4:** Download `DietPi_RPi-ARMv8-Bookworm.img.xz` or `Trixie`.
   - **Raspberry Pi 5 / Compute Module 5:** Download `DietPi_RPi5-ARMv8-Bookworm.img.xz` or `Trixie`.
3. Extract the image file (`.img`) using 7-Zip or your OS archive manager.

---

## 2. Flash to MicroSD Card or NVMe Drive

Use a reliable image writing utility such as **Raspberry Pi Imager** or **BalenaEtcher**:

1. Open **Raspberry Pi Imager**.
2. Click **OS** $\rightarrow$ **Use Custom** and select your extracted `DietPi_RPi...img` file.
3. Click **Storage** and select your target MicroSD card or USB/NVMe drive.
4. Click **WRITE** to flash the OS image.

> ⚠️ **Do not unplug the drive immediately after flashing!** Keep it connected to your PC for Step 3.

---

## 3. Headless Wi-Fi & OpenSSH Pre-Configuration

After flashing finishes, the `boot` partition (FAT32) will mount automatically on your PC (e.g. `E:\` or `/media/boot`).

### A. Configure `dietpi.txt` (Automated First Boot)
Open `dietpi.txt` on the boot drive in a text editor (VS Code, Notepad++, or nano) and modify the following parameters:

```ini
# ---------------------------------------------------------------------
# Software & Network Options
# ---------------------------------------------------------------------
AUTO_SETUP_ACCEPT_LICENSE=1

# Enable Wi-Fi adapter at first boot
AUTO_SETUP_NET_WIFI_ENABLED=1

# Network adapter configuration (1 = DHCP)
AUTO_SETUP_NET_USE_STATIC=0

# Pre-install OpenSSH Server (recommended instead of Dropbear)
AUTO_SETUP_SSH_SERVER_INDEX=-1

# Automatically reboot after firstboot installation completes
AUTO_SETUP_AUTOMATED=1

# Global Passwords (Optional - Default is 'dietpi')
# AUTO_SETUP_GLOBAL_PASSWORD=flex
```

### B. Configure `dietpi-wifi.txt` (Wi-Fi Credentials)
Open `dietpi-wifi.txt` on the boot drive and enter your local Wi-Fi SSID and Passphrase:

```ini
aWIFI_SSID[0]='Your_WiFi_Network_Name'
aWIFI_KEY[0]='Your_WiFi_Password'
aWIFI_KEYTYPE[0]='WPA-PSK'
```

> 🔒 **Note:** Ensure your Wi-Fi SSID and password do not contain unescaped quotes.

---

## 4. First Boot & Automated Initial Setup

1. Eject the MicroSD card / NVMe drive from your PC and insert it into the Raspberry Pi.
2. Connect your USB Camera and HDMI monitor.
3. Connect power to boot the Raspberry Pi.
4. **First-Boot Sequence:**
   - DietPi will automatically expand the root filesystem.
   - It will connect to your Wi-Fi network (`aWIFI_SSID[0]`).
   - It will install base APT packages (`python3`, `openssh-server`).
   - The Pi will perform a quick automatic reboot when setup finishes (~1–2 minutes).

---

## 5. Connecting & Deploying Ansible

Once the Pi reboots, find its assigned IP address from your router or via ARP scan:

```bash
# Example SSH connection (Default password: 'dietpi' or 'flex')
ssh root@<TARGET_PI_IP>
```

### Run Provisioning Playbook

On your control machine (WSL / Linux / macOS):

1. Update `inventory.ini` and `group_vars/all.yml`:
   - Set `ansible_host=<TARGET_PI_IP>` in `inventory.ini`.
   - Set `ansible_ssh_pass=dietpi` (or `flex` if changed).
2. Run the playbook:

```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

---

## 6. Updating an Existing Installation

If your kiosk is **already installed and running**, you **do not need to reflash or rebuild the OS image** to apply code fixes or system updates. 

Ansible is designed to be **incremental and idempotent**. You can selectively update specific components in seconds using Ansible tags:

### Common Selective Update Commands

#### A. Rapid Python Script Update (Sub-10 Seconds)
If you edited `gesture_engine.py`, `overlay.py`, or Wi-Fi scripts:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
```
> 💡 *Automatically reloads python scripts under `/home/` and restarts `gesture-engine.service`.*

#### B. Services & Systemd Unit Updates
If you changed systemd `.service` files or helper scripts under `/usr/local/bin`:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "services"
```

#### C. Kiosk UI & Openbox / X11 Config Updates
If you changed screen rotation, `rc.xml` key bindings, or display drivers:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "kiosk"
```

#### D. Python Environment & Pip Packages
If you added new PyPI packages to `requirements.txt`:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python_env"
```

#### E. Full System Refresh (Non-Destructive)
To verify and update all system settings without touching user data:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```
