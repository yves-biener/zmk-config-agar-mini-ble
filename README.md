# Agar Mini BLE with a Makerdiary nRF52840 MDK USB Dongle

The Klink keyboard sends key positions over ZMK split BLE to the dongle.
The dongle runs [your keymap](config/agar_mini_ble.keymap) and sends USB
keyboard reports to the computer. Leave Bluetooth on the computer off.
ZMK may still advertise a Bluetooth profile. Do not pair it with the host.

This build requires the dongle for typing. The keyboard's USB port still
supports charging and bootloader access. For layout changes, edit the
existing keymap and flash the updated dongle.

## Build with GitHub Actions

Push these files or run **Actions → Build ZMK firmware → Run workflow**
on the branch containing them. Download and extract the firmware artifact
from one successful run. The workflow and firmware use ZMK v0.3 for
compatibility with the Klink board's legacy Zephyr definition.

| Device | Normal firmware | Settings reset |
| --- | --- | --- |
| Agar Mini BLE | `agar_mini_ble-klink-zmk.uf2` | `settings_reset-klink-zmk.uf2` |
| MDK USB Dongle | `agar_mini_dongle-nrf52840_mdk_usb_dongle-zmk.uf2` | `settings_reset-nrf52840_mdk_usb_dongle-zmk.uf2` |

## First installation

1. Keep a copy of the previous standalone keyboard firmware for rollback.
   Use only the Makerdiary MDK USB Dongle with its UF2 bootloader.
2. Flash the matching **settings reset** image on each device and let
   each boot. This erases stored settings and Bluetooth bonds. For the
   keyboard, use its usual bootloader procedure. For the MDK, hold its
   button while plugging it in and copy the UF2 to the bootloader drive.
   If the button is configured as reset, double-click it to enter DFU.
3. Re-enter each bootloader and copy its **normal firmware** from the
   same run. Plug the dongle into the computer and power cycle the keyboard
   nearby. Allow a few seconds for automatic pairing and test your layers.
4. For ordinary updates, skip the reset images. If the pair stops
   reconnecting, repeat the reset and normal firmware steps on both.

See [ZMK dongles](https://zmk.dev/docs/hardware-integration/dongle) and
[Makerdiary programming](https://wiki.makerdiary.com/nrf52840-mdk-usb-dongle/programming/).
