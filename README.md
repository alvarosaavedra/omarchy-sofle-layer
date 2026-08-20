# Sofle Layer — Raspberry Pi 500

Live keyboard layer indicator for Raspberry Pi keyboards running QMK/VIA (RP2040).
This repository provides a small daemon (sofle-layerd) that reads the keyboard's
QMK debug console exposed via hidraw and publishes the active layer number to a
state file (default: $XDG_RUNTIME_DIR/sofle-layer). A UI can read that file to
show the current layer.

This fork has removed references to Omarchy and the plugin packaging and is
focused on running on a Raspberry Pi with an integrated QMK keyboard.

Requirements
- Raspberry Pi (any modern model) with a keyboard controller that runs QMK/VIA (RP2040 is common).
- Python 3
- systemd (for running as a user or system service)
- A Nerd Font if you plan to use the example QML UI

Quick manual test
1) Find your keyboard's VID:PID:
   lsusb
   Look for the line that mentions your keyboard or RP2040; the ID is in the form xxxx:yyyy

2) See the hidraw devices:
   ls -l /dev/hidraw*

3) Map hidraw device to the USB device:
   for d in /sys/class/hidraw/hidraw*; do echo "=== $d ==="; cat $d/device/uevent; done

4) Run the daemon directly (replace /dev/hidrawN or the VID:PID):
   ./sofle-layerd --device /dev/hidrawN --state-file /run/user/1000/sofle-layer --debug
   or:
   ./sofle-layerd --usb 2f:abcd --state-file /run/user/1000/sofle-layer --debug

5) While the daemon is running, press your keyboard's layer keys and check the state file:
   cat /run/user/1000/sofle-layer

Installing as a user service (systemd)
1) Copy the unit file to your user units directory:
   mkdir -p ~/.config/systemd/user
   cp sofle-layer.service ~/.config/systemd/user/sofle-layer.service

2) Edit the ExecStart in ~/.config/systemd/user/sofle-layer.service to add --device or --usb and a --state-file path if you want a custom location. Example:
   ExecStart=%h/.config/Raspberry-pi-500-layer-/sofle-layerd --device /dev/hidraw0 --state-file %t/sofle-layer

3) Reload and enable:
   systemctl --user daemon-reload
   systemctl --user enable --now sofle-layer.service

udev rule (optional but recommended)
1) Create /etc/udev/rules.d/99-sofle-layer.rules and fill in your keyboard's idVendor/idProduct (hex):
   SUBSYSTEM=="hidraw", ATTRS{idVendor}=="XXXX", ATTRS{idProduct}=="YYYY", MODE="0660", GROUP="input"

2) Reload rules and trigger:
   sudo udevadm control --reload-rules && sudo udevadm trigger
   sudo usermod -aG input $USER

Generating layer diagrams (optional)
The tools/gen-layout-json.py script in this repo can parse a QMK keymap.c and produce
~/.local/share/sofle/layers.json which some UIs can use to draw a visual representation
of each layer. Update ROW_SHAPES in the script if your LAYOUT macro differs from the
Sofle layout.

Example UI
This repository includes example QML UI files in the ui/ directory. They are
intended as examples only; if you are not running the original shell (Quickshell),
you may need to adapt these QML files or build your own UI that watches the
state file.

Support
If you need help adapting the udev rule or making the service start on boot, paste
`lsusb` output here and I will give you concrete udev and systemd lines for your
keyboard.
