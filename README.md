# Kiosk Provisioning

Ansible playbooks that turn a Raspberry Pi 4 or 5 running **DietPi OS** into a **ScreenFlex signage kiosk** with MediaPipe hand gesture control.

> **New device?** Start with the [DietPi setup guide](docs/DIETPI_SETUP_GUIDE.md). It covers flashing, first boot, deployment, updates and backups.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Updating a kiosk](#updating-a-kiosk)
- [Architecture](#architecture)
- [Ansible roles](#ansible-roles)
- [Where files are installed](#where-files-are-installed)
- [Project structure](#project-structure)
- [Setup guide](#setup-guide)

## Features

- **Gesture control:** real-time hand tracking with an on-screen overlay.
- **Hot-pluggable camera:** a `udev` rule starts the gesture engine when the camera is connected, and stops it when unplugged.
- **Wi-Fi setup screen:** appears at boot when needed, or at any time with `Ctrl + Win + W`.
- **Kiosk display:** unprivileged X11 session with Openbox, picom and portrait rotation.
- **Stable rendering:** the player uses SwiftShader software rendering, avoiding GPU driver problems.
- **Reproducible Python:** `uv` manages a Python 3.11 environment at `/home/.venv`.

## Quick start

You need Ansible on your computer, and a Pi running DietPi that you can reach over SSH.

**1. Set the target in `inventory.ini`:**

```ini
[kiosks]
kiosk-1 ansible_host=<TARGET_PI_IP>

[kiosks:vars]
ansible_user=root
ansible_ssh_pass=<YOUR_PI_PASSWORD>
```

Use a unique password for each deployment, and never commit a real one. SSH keys or [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html) are safer.

**2. Run the playbook:**

```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

**3. Optionally, follow the installation from another terminal:**

```bash
ssh root@<TARGET_PI_IP> "tail -f /var/log/dpkg.log"
```

## Updating a kiosk

Use a tag to update only one part:

| Tag | What it updates |
|---|---|
| `player` | ScreenFlex player |
| `python` | Gesture and Wi-Fi scripts |
| `services` | systemd services |
| `kiosk` | Openbox and display settings |

```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
```

## Architecture

```mermaid
graph TD
    A[Power on] --> B[Network: eth0 / wlan0]
    B --> C[Splash screen]
    C --> D[X11 session: Openbox + picom]
    D --> E{Ethernet active?}
    E -- No --> F[Wi-Fi setup screen]
    E -- Yes --> G[ScreenFlex player]
    F --> G
    G --> H[Camera detected: /dev/video0]
    H --> I[Gesture engine and overlay]
```

## Ansible roles

| Role | Tags | What it does |
|---|---|---|
| `common` | `common`, `system` | Sets up swap and installs system packages |
| `network` | `network`, `system` | Configures networking, camera rules and unused kernel modules |
| `kiosk` | `kiosk` | Creates the `kiosk` user and configures the display |
| `python_env` | `python_env` | Installs `uv`, Python 3.11 and pinned dependencies |
| `services` | `services`, `python`, `player` | Installs the scripts, systemd services, splash screen and player |

## Where files are installed

<details>
<summary>Show source and target paths</summary>

Unless noted, source files are in `roles/services/files/`.

| Component | Source | Path on the Pi | Started by |
|---|---|---|---|
| ScreenFlex player | `screenflex-player_*` | `/opt/Screenflex Player/` | Kiosk launcher |
| Kiosk launcher | `screenflex-kiosk` | `/usr/local/bin/screenflex-kiosk` | `screenflex-kiosk.service` |
| Gesture engine | `gesture_engine.py` | `/home/gesture_engine.py` | `gesture-engine.service`, when the camera is detected |
| Gesture overlay | `overlay.py` | `/home/overlay.py` | `gesture-overlay.service` |
| Hand model | `hand_landmarker.task` | `/home/hand_landmarker.task` | Gesture engine |
| Wi-Fi scripts | `wifi_*.py` | `/opt/wifi-provision/` | Wi-Fi launcher |
| Wi-Fi launcher | `launch-wifi-provision.sh` | `/usr/local/bin/launch-wifi-provision.sh` | Boot check or `Ctrl + Win + W` |
| Openbox config | `roles/kiosk/files/rc.xml` | `/home/kiosk/.config/openbox/rc.xml` | Openbox |
| Picom config | `roles/kiosk/files/picom.conf` | `/home/kiosk/.config/picom.conf` | picom |
| Camera rule | `roles/network/files/99-gesture-camera.rules` | `/etc/udev/rules.d/99-gesture-camera.rules` | udev |

</details>

## Project structure

```text
.
├── docs/DIETPI_SETUP_GUIDE.md  # Full setup and maintenance guide
├── group_vars/all.yml          # Kiosk user, Python version and paths
├── inventory.ini               # Target devices
├── playbooks/site.yml          # Main playbook
└── roles/
    ├── common/                 # System packages and swap
    ├── kiosk/                  # Display and window manager
    ├── network/                # Networking and camera rules
    ├── python_env/             # Python environment
    └── services/               # Scripts, services and player
```

## Setup guide

1. [Download DietPi](docs/DIETPI_SETUP_GUIDE.md#1-download-dietpi-os-image)
2. [Flash the microSD card](docs/DIETPI_SETUP_GUIDE.md#2-flash-to-microsd-card)
3. [Configure Wi-Fi and SSH](docs/DIETPI_SETUP_GUIDE.md#3-headless-wi-fi--openssh-pre-configuration)
4. [First boot](docs/DIETPI_SETUP_GUIDE.md#4-first-boot--automated-initial-setup)
5. [Deploy with Ansible](docs/DIETPI_SETUP_GUIDE.md#5-connecting--deploying-ansible)
6. [Monitor the logs](docs/DIETPI_SETUP_GUIDE.md#6-real-time-terminal-log-monitoring)
7. [Update an existing installation](docs/DIETPI_SETUP_GUIDE.md#7-updating-an-existing-installation)
8. [Back up and restore](docs/DIETPI_SETUP_GUIDE.md#8-full-system-image-backup--restoration)
