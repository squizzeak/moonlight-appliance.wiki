# Manual Installation

This page summarizes the initial manual workflow. The
[README](https://github.com/squizzeak/moonlight-appliance#readme) is the
authoritative installation document and includes explanations, desktop setup,
uinput troubleshooting, updating, and safety notes.

## Packages

Update official and AUR packages:

```bash
sudo pacman -Syu
yay -Sua
```

Install official dependencies:

```bash
sudo pacman -S --needed \
  base-devel bluez-utils cmake dbus gcc git layer-shell-qt \
  moonlight-qt python-evdev python-pyqt6 qt6-base qt6-tools
```

Install the AUR dependency:

```bash
yay -S --needed kdotool
```

## Clone and build

```bash
mkdir -p ~/Documents/git
git clone https://github.com/squizzeak/moonlight-appliance.git \
  ~/Documents/git/moonlight-appliance
cd ~/Documents/git/moonlight-appliance

cmake -S keyboard -B build/keyboard -DCMAKE_BUILD_TYPE=Release
cmake --build build/keyboard --parallel
```

## Install project files

```bash
install -Dm755 build/keyboard/libmoonlight-keyboard-layer.so \
  ~/.local/lib/libmoonlight-keyboard-layer.so
install -Dm755 src/moonlight-home-button \
  ~/.local/bin/moonlight-home-button
install -Dm755 src/moonlight-controller-keyboard \
  ~/.local/bin/moonlight-controller-keyboard
install -Dm644 systemd/user/moonlight-controller-keyboard.service \
  ~/.config/systemd/user/moonlight-controller-keyboard.service
install -Dm644 systemd/user/moonlight-home-button.service \
  ~/.config/systemd/user/moonlight-home-button.service
```

Load uinput, then confirm that the logged-in graphical user can write it:

```bash
sudo modprobe uinput
test -w /dev/uinput && echo "uinput is writable"
```

Do not make `/dev/uinput` world-writable. See the README for the recommended
`uaccess` rule if this check fails.

## Enable services

```bash
systemctl --user daemon-reload
systemctl --user enable --now moonlight-controller-keyboard.service
systemctl --user enable --now moonlight-home-button.service
```

## Desktop configuration

Use KDE System Settings to:

- enable SDDM automatic login for the appliance user;
- disable automatic screen locking and lock-after-resume;
- configure display power behavior for the appliance;
- set the Plasma panel to Auto Hide;
- optionally add Moonlight to Autostart.

Automating and validating this workflow is tracked in
[issue #1](https://github.com/squizzeak/moonlight-appliance/issues/1).
