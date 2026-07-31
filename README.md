# 🖥️ DietPi Kiosk & Gesture Control Signage Provisioning

[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](#)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi&logoColor=white)](#)
[![DietPi](https://img.shields.io/badge/DietPi-005B96?style=for-the-badge&logo=linux&logoColor=white)](docs/DIETPI_SETUP_GUIDE.md)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)](#)

> Automated **Ansible playbook fleet provisioning** for transforming a **[DietPi OS](docs/DIETPI_SETUP_GUIDE.md)** Raspberry Pi 4 / 5 into a production-grade **ScreenFlex Signage Kiosk** powered by **MediaPipe real-time hand gesture tracking**.

---

## ⚡ Quick Start: 3-Step Setup for Fresh DietPi Images

If you flash a fresh **[DietPi OS](docs/DIETPI_SETUP_GUIDE.md)** image onto a new Raspberry Pi (see complete [DietPi OS Clean Setup & Headless Configuration Guide](docs/DIETPI_SETUP_GUIDE.md)), follow these 3 quick steps to fully provision the kiosk:


### **Step 1: Update Target IP**
Open `inventory.ini` and `group_vars/all.yml` and set your Raspberry Pi's IP address:

- **`inventory.ini`:** `ansible_host=<YOUR_PI_IP>`
- **`group_vars/all.yml`:** `target_ip: <YOUR_PI_IP>`

### **Step 2: Run the Ansible Playbook**
Run the automated playbook from your control machine (WSL / Linux / macOS):

```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

### **Step 3: What Ansible Handles Automatically**
On a fresh DietPi installation, Ansible automatically completes 100% of the OS configuration:
1. **DRM Graphics Drivers:** Enables `dtoverlay=vc4-kms-v3d` and `hdmi_force_hotplug=1` in `/boot/firmware/config.txt`.
2. **KMS Card Binding:** Binds Xorg directly to the `vc4-drm` display controller (`kmsdev /dev/dri/card1`) on isolated `vt7`.
3. **100% Silent Boot & Reboot:** Configures `/boot/firmware/cmdline.txt` (`console=tty3 quiet loglevel=3 vt.global_cursor_default=0 splash fastboot`) and masks `getty@tty1` so TTY text never appears on boot or reboot.
4. **Python & MediaPipe Stack:** Installs system dependencies (`python3-pyqt5`, `python3-pyqt5.sip`, `python3-tk`), builds `/home/.venv`, and installs `mediapipe`, `pynput`, `qasync`, and `websockets`.
5. **App & Emergency Recovery:** Installs ScreenFlex Player `.deb` package and configures passwordless sudoers rules (`99-kiosk-wifi`) for the **`Ctrl` + `Win` + `W`** Wi-Fi recovery shortcut.
6. **CPU Optimization:** Configures `cv2.setNumThreads(1)` so MediaPipe hand tracking runs with minimal CPU overhead.

Once the playbook finishes, reboot the Pi (`reboot`), and it will boot straight into the ScreenFlex signage kiosk with gesture control enabled.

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
- **OS:** Fresh [DietPi OS](docs/DIETPI_SETUP_GUIDE.md) installation (Unified `DietPi_RPi234-ARMv8-Trixie.img.xz` supports both Pi 4 & 5)
- **Connectivity:** Network reachable with SSH enabled
- **Credentials:** Root access (`root` / default `dietpi` or custom `screenflex`)


### Control Machine
- **OS:** Linux, macOS, or Windows (WSL)
- **Tools:** Ansible (`pip install ansible`)

---

## 🚀 Setup & Provisioning

### 1. Configure Inventory

Edit `inventory.ini` to set your target kiosk IP address and SSH password:

```ini
[kiosks]
kiosk-1 ansible_host=<kiosk-ip>

[kiosks:vars]
ansible_user=root
# Default DietPi SSH password is 'dietpi'. If customized after setup, update to 'screenflex'.
ansible_ssh_pass=dietpi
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

> 💡 **Real-Time Terminal Log Monitoring:** You can open a separate terminal window while Ansible is running to stream live package extraction and installation progress:
> ```bash
> ssh root@<kiosk-ip> "tail -f /var/log/dpkg.log"
> ```

---

## 🔄 Updating an Existing Installation

If your kiosk is **already installed and operating**, you **do not need to reflash the SD card or rebuild the OS image** to push updates or bug fixes. 

Ansible is fully **incremental and idempotent**. You can selectively deploy updates to specific subsystems in seconds using tag flags:

### 📌 File Naming Rules for Updates:
- **ScreenFlex Player App (`.deb`):** Does **NOT** require the exact same filename. The Ansible playbook uses dynamic wildcard matching (`screenflex-player_*_arm64.deb`). Drop any new version (e.g. `screenflex-player_1.0.6_arm64.deb` or `screenflex-player_2.0.0_arm64.deb`) in `roles/services/files/` and delete the old `.deb` file.
- **Python Scripts & System Configs:** **MUST** keep their exact filenames (`gesture_engine.py`, `overlay.py`, `rc.xml`) because systemd service units and Openbox bind directly to these fixed paths. Replace the file *content* while preserving the filename.

### 1. Selective Update Commands

* **ScreenFlex Player App Only (.deb package update):**
  ```bash
  ansible-playbook -i inventory.ini playbooks/site.yml --tags "player"
  ```


* **Python Scripts Only (`gesture_engine.py`, `overlay.py`, `wifi_*.py`):**
  ```bash
  ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
  ```
  *(Automatically reloads scripts under `/home/` and triggers a clean restart of `gesture-engine.service`.)*

* **Systemd Services & Binary Scripts (`/usr/local/bin/`):**
  ```bash
  ansible-playbook -i inventory.ini playbooks/site.yml --tags "services"
  ```

* **X11 Display, Openbox & Screen Rotation Settings:**
  ```bash
  ansible-playbook -i inventory.ini playbooks/site.yml --tags "kiosk"
  ```

* **Python Virtualenv & Dependencies (`requirements.txt`):**
  ```bash
  ansible-playbook -i inventory.ini playbooks/site.yml --tags "python_env"
  ```

* **Full Non-Destructive System Update:**
  ```bash
  ansible-playbook -i inventory.ini playbooks/site.yml
  ```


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


