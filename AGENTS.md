# AGENTS.md — DietPi Kiosk Provisioning

This is an **Ansible** repo that provisions a DietPi OS Raspberry Pi 4/5 into a ScreenFlex signage kiosk with MediaPipe gesture control.

## Run provisioning

```bash
# Fleet (inventory.ini):
ansible-playbook -i inventory.ini playbooks/site.yml

# Single host (comma after IP is required):
ansible-playbook -i "172.16.137.113," -u root playbooks/site.yml
```

Login: `root` / `flex` (default ScreenFlex images).

## Fast script-only push (skips OS/config roles)

```bash
ansible-playbook -i inventory.ini playbooks/site.yml --tags "python"
```
Tags on roles: `common`+`system` | `network`+`system` | `kiosk` | `python_env` | `services`+`python`.

## Architecture

| Role | What it does |
|---|---|
| `common` | 2GB swap, 30+ APT packages (chromium, openbox, picom, opencv, pyqt5, flask, etc.) |
| `network` | eth0 interfaces, NetworkManager config, USB camera udev rule, modprobe disables (audio, camera, codec) |
| `kiosk` | Creates `kiosk` user, deploys Openbox `rc.xml`, picom.conf, xorg.conf, portrait rotation |
| `python_env` | Installs `uv`, Python 3.11, creates venv at `/home/.venv`, pins from `requirements.txt` |
| `services` | Python scripts, binary wrappers, systemd units, service drop-ins, splash image, Screenflex Player .deb install |

## Key quirks

- **gesture-engine.service is disabled at boot** — a udev rule triggers it when `/dev/video0` appears. `BindsTo=dev-video0.device` stops it on unplug.
- **Python scripts live in 3 places**: `/home/*.py` (gesture engine), `/opt/wifi-provision/*.py` (Wi-Fi setup), `/usr/local/bin/*` (wrapper scripts).
- **uv** manages Python versions and venvs (not plain pip).
- **Service drop-ins** live under `/etc/systemd/system/<service>.d/` — deployed via `roles/services/tasks/main.yml`.
- **Handlers**: Openbox reconfigure on `rc.xml` change; restart gesture-engine on Python script changes.
- **Screenflex Player** installed from a `.deb` at `/home/dietpi/screenflex-player_*_arm64.deb`.
- Kiosk runs as **unprivileged `kiosk` user** under X11 (`DISPLAY=:0`, Openbox + picom).
- Chromium uses **SwiftShader CPU rendering** (`--use-gl=swiftshader --disable-gpu`).


