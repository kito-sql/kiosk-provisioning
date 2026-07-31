# 🖥️ DietPi Kiosk & Gesture Control Signage Provisioning

[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](#)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi&logoColor=white)](#)
[![DietPi](https://img.shields.io/badge/DietPi-005B96?style=for-the-badge&logo=linux&logoColor=white)](docs/DIETPI_SETUP_GUIDE.md)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)](#)

> Automated **Ansible playbook fleet provisioning** for transforming a **[DietPi OS](docs/DIETPI_SETUP_GUIDE.md)** Raspberry Pi 4 / 5 into a production-grade **ScreenFlex Signage Kiosk** powered by **MediaPipe real-time hand gesture tracking**.

---

## 📖 Complete Setup & Maintenance Guide

All step-by-step instructions for flashing, pre-configuring, and maintaining DietPi OS are in the dedicated setup guide:

👉 **[DietPi OS Clean Setup & Headless Configuration Guide (docs/DIETPI_SETUP_GUIDE.md)](docs/DIETPI_SETUP_GUIDE.md)**

### Guide Sitemap:
1. 📥 **[DietPi OS Image Download](docs/DIETPI_SETUP_GUIDE.md#1-download-dietpi-os-image):** Unified `DietPi_RPi234-ARMv8-Trixie.img.xz` image supporting both Pi 4 & 5.
2. 💾 **[Flashing to MicroSD Card](docs/DIETPI_SETUP_GUIDE.md#2-flash-to-microsd-card):** Flashing with Raspberry Pi Imager or Etcher.
3. 📶 **[Headless Wi-Fi & OpenSSH Pre-Configuration](docs/DIETPI_SETUP_GUIDE.md#3-headless-wi-fi--openssh-pre-configuration):** Setting up `dietpi.txt` and `dietpi-wifi.txt` before first boot.
4. 🚀 **[Automated First Boot](docs/DIETPI_SETUP_GUIDE.md#4-first-boot--automated-initial-setup):** Non-interactive initialization sequence.
5. 🛠️ **[Ansible Playbook Deployment](docs/DIETPI_SETUP_GUIDE.md#5-connecting--deploying-ansible):** Executing Ansible provisioning.
6. 📺 **[Real-Time Terminal Log Monitoring](docs/DIETPI_SETUP_GUIDE.md#6-real-time-terminal-log-monitoring):** Streaming installation progress via `tail -f /var/log/dpkg.log`.
7. 🔄 **[Updating Existing Installations](docs/DIETPI_SETUP_GUIDE.md#7-updating-an-existing-installation):** Fast, selective updates using tags (`--tags "player"`, `--tags "python"`).
8. 💾 **[Full System Image Backup & Restoration](docs/DIETPI_SETUP_GUIDE.md#8-full-system-image-backup--restoration):** Streaming `.img.gz` live disk backup directly over SSH.

---

## ✨ Key Features

- **MediaPipe Gesture Engine** — Real-time hand tracking and spatial gesture overlay for interactive kiosk displays.
- **Dynamic Hot-Pluggable Hardware** — `udev` rule integration (`BindsTo=dev-video0.device`) automatically manages `gesture-engine.service` on camera plug/unplug.
- **Interactive Wi-Fi Provisioning Overlay** — Fallback UI and interactive setup triggered at boot or dynamically via emergency hotkey (`Ctrl + Win + W`).
- **Optimized Display Stack** — Unprivileged X11 (`DISPLAY=:0`) running Openbox window manager, `picom` compositor, and portrait mode screen rotation.
- **Accelerated CPU Rendering** — Chromium kiosk running ScreenFlex Player via SwiftShader CPU rendering (`--use-gl=swiftshader --disable-gpu`).
- **Modern Python Tooling** — Managed via `uv` with reproducible Python 3.11 virtual environments locked at `/home/.venv`.

---

## 🏗️ Architecture & Boot Order

```mermaid
graph TD
    A[Power On / Boot] --> B[Network Interfaces eth0/wlan0]
    B --> C[Splash Screen: screenflex-framebuffer-splash]
    C --> D[Kiosk X11 Session: Openbox + picom]
    D --> E{Ethernet Active?}
    E -- No --> F[Wi-Fi Provisioning Overlay]
    E -- Yes --> G[ScreenFlex Player Kiosk Chromium]
    F --> G
    G --> H[udev Detection: /dev/video0]
    H --> I[gesture-engine.service & MediaPipe Overlay]
```

### Ansible Roles Breakdown

| Role | Tag | Purpose & Responsibilities |
|---|---|---|
| `common` | `common`, `system` | Configures 2 GB swap file, installs 30+ APT packages (Chromium, Openbox, picom, OpenCV, PyQt5, Flask, etc.) |
| `network` | `network`, `system` | Sets up `eth0` network interfaces, NetworkManager config, USB camera udev rules, and disables unused kernel modules |
| `kiosk` | `kiosk` | Provisions `kiosk` system user, Openbox `rc.xml`, picom compositor, Xorg configs, and portrait rotation scripts |
| `python_env` | `python_env` | Installs `uv` package manager, sets up Python 3.11 virtualenv at `/home/.venv`, and pins dependencies |
| `services` | `services`, `python`, `player` | Deploys Python gesture/Wi-Fi scripts, systemd unit files & drop-ins, boot splash, and installs ScreenFlex Player .deb |

---

## 🧩 Core OS Components & File Placements

| Component / File | Repository Source Path | Target Raspberry Pi System Path | Systemd Service / Trigger |
|---|---|---|---|
| 🖥️ **ScreenFlex Player App** | `roles/services/files/screenflex-player_*` | `/home/dietpi/` $\rightarrow$ `/opt/Screenflex Player/` | Installed cleanly via `apt` / `.bin` |
| 🚀 **Kiosk Launcher** (`screenflex-kiosk`) | `roles/services/files/screenflex-kiosk` | `/usr/local/bin/screenflex-kiosk` | `screenflex-kiosk.service` |
| 🖐️ **Gesture Engine** (`gesture_engine.py`) | `roles/services/files/gesture_engine.py` | `/home/gesture_engine.py` | `gesture-engine.service` *(udev trigger on `/dev/video0`)* |
| 🎨 **Gesture Overlay** (`overlay.py`) | `roles/services/files/overlay.py` | `/home/overlay.py` | `gesture-overlay.service` |
| 🎯 **MediaPipe Model** (`hand_landmarker.task`) | `roles/services/files/hand_landmarker.task` | `/home/hand_landmarker.task` | Used by `gesture_engine.py` |
| 📶 **Wi-Fi Scripts** (`wifi_*.py`) | `roles/services/files/wifi_*.py` | `/opt/wifi-provision/` | Launched via `launch-wifi-provision.sh` |
| 🔑 **Wi-Fi Launcher** (`launch-wifi-provision.sh`) | `roles/services/files/launch-wifi-provision.sh` | `/usr/local/bin/launch-wifi-provision.sh` | Triggered by boot check or `Ctrl+Win+W` |
| 🪟 **Openbox Config** (`rc.xml`) | `roles/kiosk/files/rc.xml` | `/home/kiosk/.config/openbox/rc.xml` | Openbox Window Manager |
| 🌫️ **Picom Config** (`picom.conf`) | `roles/kiosk/files/picom.conf` | `/home/kiosk/.config/picom.conf` | `picom` compositor |
| 🔌 **Udev Rule** (`99-gesture-camera.rules`) | `roles/network/files/99-gesture-camera.rules` | `/etc/udev/rules.d/99-gesture-camera.rules` | Triggers `gesture-engine.service` |

---

## 📂 Repository Structure

```text
.
├── docs/
│   └── DIETPI_SETUP_GUIDE.md # Complete DietPi setup, Wi-Fi pre-config & update guide
├── group_vars/
│   └── all.yml               # Global configuration variables (user, python version, venv path)
├── inventory.ini             # Target host definitions & SSH parameters
├── playbooks/
│   └── site.yml              # Main Ansible orchestration playbook
└── roles/
    ├── common/               # Core OS dependencies & swap configuration
    ├── kiosk/                # Display manager, Openbox, picom & desktop configuration
    ├── network/              # NetworkManager setup & USB udev rules
    ├── python_env/           # Python 3.11 & uv environment setup
    └── services/             # Application scripts, systemd services & ScreenFlex player
```

---

## ⚡ Quick Deployment Commands

```bash
# 1. Update target IP in inventory.ini
[kiosks]
kiosk-1 ansible_host=<TARGET_PI_IP>

[kiosks:vars]
ansible_user=root
ansible_ssh_pass=screenflex  # (or 'dietpi' if stock DietPi image)

# 2. Run full playbook
ansible-playbook -i inventory.ini playbooks/site.yml

# 3. Stream real-time installation logs in a separate terminal window
ssh root@<TARGET_PI_IP> "tail -f /var/log/dpkg.log"

# 4. Selective update commands for existing installations:
ansible-playbook -i inventory.ini playbooks/site.yml --tags "player"   # Update ScreenFlex .deb app
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"   # Update Python gesture scripts
ansible-playbook -i inventory.ini playbooks/site.yml --tags "services" # Update systemd unit files
ansible-playbook -i inventory.ini playbooks/site.yml --tags "kiosk"    # Update Openbox / display rules
```

For complete step-by-step setup instructions, see **[docs/DIETPI_SETUP_GUIDE.md](docs/DIETPI_SETUP_GUIDE.md)**.
