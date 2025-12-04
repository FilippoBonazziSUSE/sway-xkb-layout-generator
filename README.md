# sway-xkb-layout-generator

Generate a Sway keyboard configuration block with the xkb_* options
corresponding to the XKB* variables found in `/etc/vconsole.conf`.

## Requirements

- `udev` (for `/etc/vconsole.conf`)
- `systemd` (for `localectl`)
- `grep`
