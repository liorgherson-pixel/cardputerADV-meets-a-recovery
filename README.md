# Cardputer ADV Recovery

A tiny launcher and recovery menu for the **M5Stack Cardputer ADV**.

> Experimental. Use at your own risk.

## Features
- Boots straight into your last firmware
- Flipper port + Bruce dualboot, with their switch buttons
- Install `.bin` files from the SD card
- Launch, rename or delete firmware
- Use the SD card as a USB drive

## Install
1. Download `recovery.bin` from **Releases**.
2. Switch off the Cardputer, hold **G0**, plug in USB, let go.
3. Open https://web.esphome.io, connect, and install `recovery.bin`.
4. Press reset.

This replaces what is on the internal flash. Back up first.

## Open recovery
Hold **Enter** while turning on or resetting, for 3 seconds.

## Controls
| Key | Action |
|---|---|
| `;` | Up |
| `.` | Down |
| Enter | Select |
| Del | Back |

## Limits
- Holds two firmwares: slot 1 up to 2.9 MB, slot 2 up to 3.9 MB
- For the Flipper/Bruce switch buttons, Flipper goes in slot 1
- SD card must be FAT32
