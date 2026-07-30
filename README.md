# DietPi Kiosk & Gesture Control Signage Provisioning

Ansible automation that provisions a DietPi OS Raspberry Pi 5 into a ScreenFlex signage kiosk with MediaPipe-based hand gesture control.

---

## Architecture

| Role | Purpose |
|---|---|
| `common` | 2 GB swap, 30+ APT packages (Chromium, Openbox, picom, OpenCV, PyQt5, Flask, etc.) |
| `network` | `eth0` interfaces, NetworkManager config, USB camera udev rule, modprobe disables |
| `kiosk` | Creates `kiosk` user, deploys Openbox `rc.xml`, picom compositor, Xorg config, portrait rotation |
| `python_env` | Installs `uv` + Python 3.11, creates venv at `/home/.venv`, pins from `requirements.txt` |
| `services` | Python scripts, binary wrappers, systemd unit files + drop-ins, splash image, ScreenFlex Player .deb install |

### Boot order

1. **Network** — `eth0` brought up; metric prioritises wired over Wi-Fi
2. **Splash** — `screenflex-framebuffer-splash.service` draws boot image to framebuffer
3. **Kiosk session** — `screenflex-kiosk.service` starts unprivileged X11 (`DISPLAY=:0`) with Openbox + picom
4. **Boot gate / Wi-Fi provisioning** — On first boot, skips to kiosk if Ethernet is active; otherwise launches interactive Wi-Fi overlay
5. **Kiosk player** — ScreenFlex Player (Chromium) with SwiftShader CPU rendering (`--use-gl=swiftshader --disable-gpu`)
6. **Gesture engine** — `gesture-engine.service` is **disabled at boot**; triggered by udev when `/dev/video0` appears. `BindsTo=dev-video0.device` stops it on camera unplug
7. **Gesture overlay** — MediaPipe Qt hand-tracking overlay rendered inside the X11 session

---

## Prerequisites

**Target (Raspberry Pi 5 / ARM64)**
- Fresh DietPi OS install
- SSH enabled, reachable on the network
- Root access (default ScreenFlex password applies)

**Control machine**
- Linux, macOS, or Windows (WSL)
- Ansible (`pip install ansible`)

---

## Setup & deployment

### 1. Configure inventory

Edit `inventory.ini`:

```ini
[kiosks]
kiosk-1 ansible_host=<kiosk-ip>

[kiosks:vars]
ansible_user=root
ansible_ssh_pass=<password>
ansible_python_interpreter=/usr/bin/python3
```

Adjust variables in `group_vars/all.yml`:

```yaml
kiosk_user: kiosk
python_version: 3.11
venv_path: /home/.venv
target_ip: <kiosk-ip>
```

### 2. Establish SSH access

```bash
ssh-copy-id root@<kiosk-ip>
```

### 3. Run provisioning

**Fleet** (uses `inventory.ini`):

```bash
ansible-playbook -i inventory.ini playbooks/site.yml
```

**Single host** (trailing comma is required):

```bash
ansible-playbook -i "<kiosk-ip>," -u root playbooks/site.yml
```

---

## Quick script-only push

Skip OS and config roles, push only Python scripts:

```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
```

This triggers a `gesture-engine.service` restart on any changed file.

---

## Post-deployment

### Recovery keyboard shortcut

Press **Ctrl + Windows + w** to launch the Wi-Fi setup overlay while the kiosk is running. (Remote clients may need "Send System Keys" enabled.)

### Service status

```bash
systemctl status screenflex-kiosk.service   # Kiosk player
systemctl status gesture-engine.service      # Gesture engine (only active when camera is plugged in)
systemctl status dev-video0.device           # Camera device unit
```

### Logs

```bash
journalctl -u screenflex-kiosk.service --since "1 hour ago" | grep wifi_provision
journalctl -u gesture-engine.service -f
```

---

## Modifying the system

Edit files locally, then re-run the playbook.

| What to edit | Where it lives |
|---|---|
| Python scripts (gesture, overlay, Wi-Fi) | `roles/services/files/*.py` |
| Openbox keyboard shortcuts | `roles/kiosk/files/rc.xml` |
| System config (udev, interfaces, modprobe) | `roles/network/files/` |

Ansible uploads only changed files and triggers handlers automatically:

- **`rc.xml` change** → `openbox --reconfigure`
- **Python script change** → `gesture-engine.service` restart

---

## Key details

- Python is managed via **`uv`** (not plain pip) — venv at `/home/.venv`
- Service **drop-ins** live at `/etc/systemd/system/<service>.d/`
- `gesture-engine.service` is **disabled at boot**; udev triggers it on camera plug
- Chromium uses **SwiftShader CPU rendering** (`--use-gl=swiftshader --disable-gpu`)
- Kiosk runs as **unprivileged `kiosk` user** with Openbox + picom under X11
