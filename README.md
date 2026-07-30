# 🖥️ DietPi Kiosk & Gesture Control Signage Provisioning

[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](#)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi&logoColor=white)](#)
[![DietPi](https://img.shields.io/badge/DietPi-005B96?style=for-the-badge&logo=linux&logoColor=white)](#)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)](#)

> Automated **Ansible playbook fleet provisioning** for transforming a **DietPi OS Raspberry Pi 4 / 5** into a production-grade **ScreenFlex Signage Kiosk** powered by **MediaPipe real-time hand gesture tracking**.

---

## ✨ Key Features

- **MediaPipe Gesture Engine** — Real-time hand tracking and spatial gesture overlay for interactive kiosk displays.
- **Dynamic Hot-Pluggable Hardware** — `udev` rule integration (`BindsTo=dev-video0.device`) automatically manages `gesture-engine.service` on camera plug/unplug.
- **Interactive Wi-Fi Provisioning Overlay** — Fallback UI and interactive setup triggered at boot or dynamically via emergency hotkey (`Ctrl + Win + W`).
- **Optimized Display Stack** — Unprivileged X11 (`DISPLAY=:0`) running Openbox window manager, `picom` compositor, and portrait mode screen rotation.
- **Accelerated CPU Rendering** — Chromium kiosk running ScreenFlex Player via SwiftShader CPU rendering (`--use-gl=swiftshader --disable-gpu`).
- **Modern Python Tooling** — Managed via `uv` with reproducible Python 3.11 virtual environments locked at `/home/.venv`.
- **Incremental Push & Fast Tagging** — Ansible tag support (`--tags "python"`) for rapid sub-minute deployment of script updates without re-provisioning OS stack.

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
| `services` | `services`, `python` | Deploys Python gesture/Wi-Fi scripts, systemd unit files & drop-ins, boot splash, and installs ScreenFlex Player .deb |

---

## 🧩 Core OS Components & File Placements

| Component / File | Repository Source Path | Target Raspberry Pi System Path | Systemd Service / Trigger |
|---|---|---|---|
| 🖐️ **Gesture Engine** (`gesture_engine.py`) | `roles/services/files/gesture_engine.py` | `/home/gesture_engine.py` | `gesture-engine.service` *(udev trigger on `/dev/video0`)* |
| 🎯 **MediaPipe Model** (`hand_landmarker.task`) | `roles/services/files/hand_landmarker.task` | `/home/hand_landmarker.task` | Used by `gesture_engine.py` |
| 🎨 **Gesture Overlay** (`overlay.py`) | `roles/services/files/overlay.py` | `/home/overlay.py` | `gesture-overlay.service` |
| 🖥️ **ScreenFlex Player (.deb)** | `roles/services/files/screenflex-player_1.0.5_arm64.deb` | `/home/dietpi/` $\rightarrow$ `/opt/Screenflex Player/` | Installed via `apt` |
| 🚀 **Kiosk Launcher** (`screenflex-kiosk`) | `roles/services/files/screenflex-kiosk` | `/usr/local/bin/screenflex-kiosk` | `screenflex-kiosk.service` |
| 📶 **Wi-Fi Scripts** (`wifi_*.py`) | `roles/services/files/wifi_*.py` | `/opt/wifi-provision/` | Launched via `launch-wifi-provision.sh` |
| 🔑 **Wi-Fi Launcher** (`launch-wifi-provision.sh`) | `roles/services/files/launch-wifi-provision.sh` | `/usr/local/bin/launch-wifi-provision.sh` | Triggered by boot check or `Ctrl+Win+W` |
| 🪟 **Openbox Config** (`rc.xml`) | `roles/kiosk/files/rc.xml` | `/home/kiosk/.config/openbox/rc.xml` | Openbox Window Manager (`rc.xml` handler) |
| 🌫️ **Picom Config** (`picom.conf`) | `roles/kiosk/files/picom.conf` | `/home/kiosk/.config/picom.conf` | `picom` compositor |
| 🔌 **Udev Rule** (`99-gesture-camera.rules`) | `roles/network/files/99-gesture-camera.rules` | `/etc/udev/rules.d/99-gesture-camera.rules` | Triggers `gesture-engine.service` |

---

### Detailed File Breakdown & Architecture

#### 🖐️ Gesture Engine (`gesture_engine.py`)
- **Repository Source:** `roles/services/files/gesture_engine.py`
- **Target System Path:** `/home/gesture_engine.py`
- **Systemd Unit Location:** `/etc/systemd/system/gesture-engine.service` *(dynamically triggered via udev rule `/etc/udev/rules.d/99-gesture-camera.rules` when `/dev/video0` is plugged in)*
- **Description:** Headless background daemon responsible for real-time computer vision and gesture recognition:
  - Captures webcam frames from `/dev/video0` using OpenCV.
  - Tracks 21 3D hand landmarks via Google MediaPipe Tasks API (`/home/hand_landmarker.task`).
  - Applies Exponential Moving Average (EMA) temporal smoothing to eliminate cursor jitter.
  - Evaluates spatial gesture states (`CLICK`/`PINCH`, `SWIPE_LEFT`, `SWIPE_RIGHT`, `HOLD`, `DRAG`) and emits OS-level mouse inputs via `xdotool`.
  - Broadcasts real-time JSON frames (cursor position + all 21 hand landmarks) over a WebSocket server at `ws://localhost:8765`.

#### 🎨 Visual Gesture Overlay (`overlay.py`)
- **Repository Source:** `roles/services/files/overlay.py`
- **Target System Path:** `/home/overlay.py`
- **Systemd Unit Location:** `/etc/systemd/system/gesture-overlay.service` *(runs under `kiosk` user on `DISPLAY=:0`)*
- **Description:** Fullscreen, transparent PyQt5 overlay rendered directly above the kiosk signage application:
  - Connects to `gesture_engine.py` over WebSocket (`ws://localhost:8765`) with automatic reconnection logic.
  - Renders a color-coded 21-point hand skeleton, camera-mirrored cursor, click pulse animations, and live status feedback.
  - Utilizes `picom` compositor (`--backend xrender`) under X11 to maintain window transparency over the signage player.

#### 🖥️ ScreenFlex Signage Player (`screenflex-player` & `screenflex-kiosk`)
- **Repository Source:** `roles/services/files/screenflex-player_1.0.5_arm64.deb` & `roles/services/files/screenflex-kiosk`
- **Target System Path:** `/home/dietpi/screenflex-player_1.0.5_arm64.deb` $\rightarrow$ installed to `/opt/Screenflex Player/`, binary wrapper at `/usr/local/bin/screenflex-kiosk`, symlink at `/home/dietpi/screenflex-player`
- **Systemd Unit Location:** `/etc/systemd/system/screenflex-kiosk.service`
- **Description:** Primary digital signage content engine running inside an unprivileged X11 session:
  - Launches ScreenFlex Player in fullscreen kiosk mode on Openbox window manager (`DISPLAY=:0`).
  - Configured with `--use-gl=swiftshader --disable-gpu` (CPU SwiftShader rendering) to avoid GPU memory contention with MediaPipe and PyQt5.
  - Suppresses display blanking (`xset -dpms s off`) and enforces black background initialization (`--background-color=#000000`) to eliminate startup screen flashes.

#### 📶 Wi-Fi Provisioning Overlay (`wifi_*.py`)
- **Repository Source:** `roles/services/files/wifi_*.py` & `roles/services/files/launch-wifi-provision.sh`
- **Target System Path:** `/opt/wifi-provision/wifi_*.py` & `/usr/local/bin/launch-wifi-provision.sh`
- **Description:** Interactive PyQt5 network setup tool (`wifi_provision.py`, `wifi_overlay.py`, `wifi_connector.py`, `wifi_scanner.py`):
  - Launches automatically on boot if Ethernet is disconnected, or on demand via `Ctrl + Win + W` shortcut.
  - Integrates with NetworkManager (`nmcli`) to scan, authenticate, and connect to Wi-Fi access points without closing the kiosk environment.

---

## 📂 Repository Structure

```text
.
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

## 📋 Prerequisites

### Target Device
- **Hardware:** Raspberry Pi 4 / 5 (ARM64)
- **OS:** Fresh [DietPi OS](https://dietpi.com/) installation
- **Connectivity:** Network reachable with SSH enabled
- **Credentials:** Root access (`root` / `flex`)

### Control Machine
- **OS:** Linux, macOS, or Windows (WSL)
- **Tools:** Ansible (`pip install ansible`)

---

## 🚀 Setup & Provisioning

### 1. Configure Inventory

Edit `inventory.ini` to set your target kiosk IP address:

```ini
[kiosks]
kiosk-1 ansible_host=<kiosk-ip>

[kiosks:vars]
ansible_user=root
ansible_ssh_pass=flex
ansible_python_interpreter=/usr/bin/python3
```

Verify or adjust target variables in `group_vars/all.yml`:

```yaml
kiosk_user: kiosk
python_version: 3.11
venv_path: /home/.venv
target_ip: <kiosk-ip>
```

### 2. Copy SSH Credentials (Optional)

```bash
ssh-copy-id root@<kiosk-ip>
```

### 3. Run Playbook

**Fleet Provisioning:**
```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

**Single Host Deployment** *(trailing comma is required)*:
```bash
ansible-playbook -i "<kiosk-ip>," -u root playbooks/site.yml
```

---

## ⚡ Fast Script-Only Push

To deploy Python script updates without re-running system and OS provisioning roles:

```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
```

> 💡 **Note:** Changing any Python script automatically triggers Ansible handlers to restart `gesture-engine.service`.

---

## 🎮 Operations & Maintenance

### Emergency Wi-Fi Recovery Shortcut
While the kiosk is running, press **`Ctrl` + `Win` + `W`** to instantly launch the interactive Wi-Fi setup overlay. *(If accessing via VNC/Remote desktop, ensure "Send System Keys" is enabled.)*

### Systemd Service Monitoring

```bash
# Check status of kiosk display player
systemctl status screenflex-kiosk.service

# Check status of gesture engine (active only when USB camera is connected)
systemctl status gesture-engine.service

# Inspect USB camera device unit
systemctl status dev-video0.device
```

### Real-Time Logs

```bash
# Stream gesture engine logs
journalctl -u gesture-engine.service -f

# View recent Wi-Fi provisioning events
journalctl -u screenflex-kiosk.service --since "1 hour ago" | grep wifi_provision
```

---

## 🔧 Modifying the System

Edit source files locally and re-run the playbook. Ansible applies updates incrementally and handles service reloads automatically:

| File to Edit | Target Location | Automated Handler Action |
|---|---|---|
| Python scripts (`gesture_engine.py`, `overlay.py`, `wifi_*.py`) | `roles/services/files/` | Restarts `gesture-engine.service` |
| Openbox shortcuts & window behavior | `roles/kiosk/files/rc.xml` | Runs `openbox --reconfigure` |
| System config (`udev`, network interfaces, modprobe) | `roles/network/files/` | Reloads `udev` & network rules |

---

## 💡 Architecture Quirks & System Notes

- **`uv` Package Manager:** Fast Python package management creates isolated venv at `/home/.venv`.
- **Dynamic Udev Device Binding:** `gesture-engine.service` is disabled at boot and automatically bound to `dev-video0.device`. Unplugging the USB camera safely stops the engine.
- **SwiftShader CPU Fallback:** Chromium operates with `--use-gl=swiftshader --disable-gpu` to guarantee stable video playback and eliminate GPU memory contention with PyQt5 overlay.
- **Modular Systemd Drop-Ins:** Custom drop-in overrides are deployed under `/etc/systemd/system/<service>.d/`.
- **Least-Privilege Execution:** Kiosk UI and gesture overlays run strictly as the unprivileged `kiosk` user under X11 (`DISPLAY=:0`).


