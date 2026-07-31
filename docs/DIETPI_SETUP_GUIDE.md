# 🍓 DietPi OS Clean Setup & Headless Configuration Guide

This guide walks you step-by-step through downloading, flashing, and headlessly pre-configuring a fresh **DietPi OS** image with automatic Wi-Fi connection, OpenSSH server, and non-interactive first-boot setup for the ScreenFlex Kiosk system.

---

## 📑 Table of Contents
1. [Download DietPi OS Image](#1-download-dietpi-os-image)
2. [Flash to MicroSD Card](#2-flash-to-microsd-card)
3. [Headless Wi-Fi & OpenSSH Pre-Configuration](#3-headless-wi-fi--openssh-pre-configuration)
4. [First Boot & Automated Initial Setup](#4-first-boot--automated-initial-setup)
5. [Connecting & Deploying Ansible](#5-connecting--deploying-ansible)
6. [Real-Time Terminal Log Monitoring](#6-real-time-terminal-log-monitoring)
7. [Updating an Existing Installation](#7-updating-an-existing-installation)
8. [Full System Image Backup & Restoration](#8-full-system-image-backup--restoration)

---

## 1. Download DietPi OS Image

1. Visit the official DietPi download page: [dietpi.com/downloads](https://dietpi.com/)
2. Download the unified 64-bit ARMv8 image:
   - **Unified Pi 4 & Pi 5 Image:** `DietPi_RPi234-ARMv8-Trixie.img.xz` (or Bookworm).
   - *(Note: A single DietPi ARMv8 64-bit image supports Raspberry Pi 4, Pi 5, CM4, and CM5).*
3. Extract the compressed image file (`.img`) using 7-Zip or your OS archive manager.


---

## 2. Flash to MicroSD Card

Use a reliable image writing utility such as **Raspberry Pi Imager** or **BalenaEtcher**:

1. Open **Raspberry Pi Imager**.
2. Click **OS** $\rightarrow$ **Use Custom** and select your extracted `DietPi_RPi...img` file.
3. Click **Storage** and select your target MicroSD card.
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

# Enable Wi-Fi adapter at first boot (1 = Enabled/Wi-Fi active, 0 = Disabled/Ethernet only)
AUTO_SETUP_NET_WIFI_ENABLED=1

# Network IP configuration method (0 = DHCP automatic IP assignment, 1 = Static IP address)
AUTO_SETUP_NET_USE_STATIC=0

# Pre-install OpenSSH Server (-2 = OpenSSH, -1 = Dropbear)
AUTO_SETUP_SSH_SERVER_INDEX=-2

# Automatically reboot after firstboot installation completes
AUTO_SETUP_AUTOMATED=1

# Pre-set global SSH and root password to 'screenflex' (prevents mandatory first-boot password change prompts)
AUTO_SETUP_GLOBAL_PASSWORD=screenflex
```

> ⚠️ **SSH Password & First-Boot Notice:**
> - Unmodified DietPi images default to password `dietpi`. Leaving `AUTO_SETUP_GLOBAL_PASSWORD` commented out causes DietPi to prompt for password renewal on first login.
> - Setting `AUTO_SETUP_GLOBAL_PASSWORD=screenflex` in `dietpi.txt` configures your password non-interactively on first boot and prevents password expiration/renewal scripts from triggering.
> - Verify that `ansible_ssh_pass` in `inventory.ini` matches your target Pi's active password (`screenflex`).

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

1. Eject the MicroSD card from your PC and insert it into the Raspberry Pi.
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

### SSH Credentials:
- **Target Pi Password:** `screenflex` (pre-configured in `inventory.ini`)
- **Default Out-of-the-Box DietPi Image Password:** `dietpi` *(if `AUTO_SETUP_GLOBAL_PASSWORD` was omitted)*

### Run Provisioning Playbook

On your control machine (WSL / Linux / macOS):

1. Update `inventory.ini`:
   - Set `ansible_host=<TARGET_PI_IP>` in `inventory.ini`.
   - Verify `ansible_ssh_pass=screenflex` (or set to `dietpi` if using a stock image).
2. Run the playbook:

```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

---

## 6. Real-Time Terminal Log Monitoring

While Ansible is provisioning the kiosk stack in your main terminal window, you can view **real-time package extraction and system logs** in a separate terminal window:

```bash
# Stream APT and dpkg package installation live from the Pi
ssh root@<TARGET_PI_IP> "tail -f /var/log/dpkg.log"
```

Or run Ansible in verbose mode to see live task details:

```bash
ansible-playbook -v -i inventory.ini playbooks/site.yml
```

---

## 7. Updating an Existing Installation

If your kiosk is **already installed and operating**, you **do not need to reflash or rebuild the OS image** to apply code fixes, update the ScreenFlex app, or push system updates. 

Ansible is fully **incremental and idempotent**. You can selectively deploy updates in seconds using tags.

### 📌 File Naming Rules for Updates:
- **ScreenFlex Player App (`.deb` / `.bin`):** Does **NOT** require the exact same filename. The Ansible playbook uses dynamic matching (`screenflex-player_*_arm64.deb` or `*.bin`). When updating, Ansible automatically stops any running kiosk service, purges/deletes previous `.bin` and `.deb` installer files and old application binaries from `/home/dietpi/` and `/opt/Screenflex Player`, performs a clean installation, cleans up installer files, and restarts the service.
- **Python Scripts & System Configs:** **MUST** keep their exact filenames (`gesture_engine.py`, `overlay.py`, `rc.xml`) because systemd service units and Openbox bind directly to these fixed paths. Replace the file *content* while preserving the filename.

### Common Selective Update Commands

#### A. Update ScreenFlex Player Application (.deb / .bin)
To deploy an updated version of the ScreenFlex Player package cleanly:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "player"
```


#### B. Rapid Python Script Update (Sub-10 Seconds)
If you edited `gesture_engine.py`, `overlay.py`, or Wi-Fi scripts:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
```

#### C. Services & Systemd Unit Updates
If you changed systemd `.service` files or helper scripts under `/usr/local/bin`:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "services"
```

#### D. Kiosk UI & Openbox / X11 Config Updates
If you changed screen rotation, `rc.xml` key bindings, or display drivers:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "kiosk"
```

#### E. Python Environment & Pip Packages
If you added new PyPI packages to `requirements.txt`:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python_env"
```

#### F. Full System Refresh (Non-Destructive)
To verify and update all system settings without touching user data:
```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

---

## 8. Full System Image Backup & Restoration

This section provides a step-by-step guide to streaming a full bit-for-bit raw disk backup (`.img.gz`) directly from a running Raspberry Pi over **SSH** to your workstation with live **gzip** compression. This allows you to clone a fully provisioned kiosk deployment without removing the MicroSD card.

### A. Pre-Backup Optimization (Zeroing Free Space)

Before backing up, zeroing unallocated block space on the Pi allows `gzip` compression to shrink the image file to only the actual data size:

```bash
# SSH into the Raspberry Pi as root
ssh root@<TARGET_PI_IP>

# Clean up APT cache & temporary logs
apt-get clean
journalctl --vacuum-time=1d

# Fill unallocated free space with zeroes for maximum SD card compression
dd if=/dev/zero of=/zero.small.status bs=1M status=progress || true; rm -f /zero.small.status
exit
```

---

### B. Remote SSH Live Disk Backup Command (`dd` + `gzip`)

Run the following command from your **workstation terminal (Linux / macOS / WSL)** to create the compressed backup image (`screenflex_kiosk_backup.img.gz`):

```bash
ssh root@<TARGET_PI_IP> "dd if=/dev/mmcblk0 bs=4M status=progress" | gzip -c -9 > screenflex_kiosk_backup.img.gz
```

---

### C. Decompressing the Backup Image Prior to Restoring

Before flashing or restoring the backup image, run the `gzip` decompression command on your workstation terminal:

```bash
# Decompress screenflex_kiosk_backup.img.gz to raw .img file
gzip -d screenflex_kiosk_backup.img.gz
```
> 💡 *Or keep `.img.gz` compressed if flashing directly via Raspberry Pi Imager or BalenaEtcher.*

---

### D. Restoring Backup Image to New Hardware (Raspberry Pi Imager / BalenaEtcher)

1. Open **Raspberry Pi Imager** or **BalenaEtcher** on your workstation.
2. Select **OS** $\rightarrow$ **Use Custom** (or **Flash from file**).
3. Select your decompressed raw image file: `screenflex_kiosk_backup.img` (or direct `.img.gz` archive).
4. Select your target MicroSD card.
5. Click **WRITE** to flash the backup image.


