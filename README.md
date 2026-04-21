# FINLUX 42 EDID Override for Linux

This repository contains a custom EDID override for an older FINLUX 42-inch TV that reports incorrect display information on Linux.

## What it fixes

The original TV EDID exposed contradictory or incorrect metadata, including:

- wrong physical size reporting (16 cm x 9 cm instead of about 93 cm x 52 cm)
- generic monitor identity (`OEM`, `42W_LCD_TV`)
- inconsistent timing/range information
- Linux selecting poor default modes such as 1080i instead of 1080p60
- broken scaling behavior in some applications

This custom EDID was built from the original TV dump and patched to provide cleaner, more useful information for Linux.

## What is changed

The custom EDID includes these adjustments:

- physical size changed to **93 cm x 52 cm**
- display name changed to **FINLUX 42**
- preferred timing changed to **1920x1080 @ 60 Hz progressive**
- CTA native mode changed to **VIC 16 / 1080p60**
- range limits adjusted to values compatible with 1080p60

## Files

- `finlux-clean-1080p60.bin` - binary EDID file used by Linux firmware override
- `finlux-clean-1080p60.hex` - hex dump of the same EDID
- `finlux-clean-1080p60.txt` - short patch notes

## Use on Linux

Copy the EDID file into the firmware directory:

```bash
sudo mkdir -p /usr/lib/firmware/edid
sudo cp finlux-clean-1080p60.bin /usr/lib/firmware/edid/finlux-clean-1080p60.bin
```

Edit GRUB:

```bash
sudo nano /etc/default/grub
```

Set the kernel parameter like this:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash drm.edid_firmware=HDMI-A-1:edid/finlux-clean-1080p60.bin"
```

Then rebuild boot files and reboot:

```bash
sudo update-grub
sudo update-initramfs -u -k all
sudo reboot
```

## Verify

After reboot, verify that the custom EDID is loaded:

```bash
edid-decode /sys/class/drm/card0-HDMI-A-1/edid
xrandr --query
xrandr --prop | sed -n '/^HDMI-0 connected/,/^[A-Z]/p'
```

Expected results:

- physical size reported close to **930 mm x 520 mm**
- `1920x1080` available at **60 Hz**
- better default mode selection under Linux
- improved scaling behavior on affected applications

## Optional: force 1080p60 in session

Some systems may still come up in 1080i. If that happens, force 1080p60 after login:

```bash
xrandr --output HDMI-0 --mode 1920x1080 --rate 60
```

## Notes

- Connector names may differ between systems. Linux kernel DRM naming (`HDMI-A-1`) is not always the same as Xorg/xrandr naming (`HDMI-0`).
- Use this EDID only if your TV behaves similarly or has the same original EDID.
- If boot display output breaks, temporarily remove the `drm.edid_firmware=...` parameter from GRUB and boot once without the override.
