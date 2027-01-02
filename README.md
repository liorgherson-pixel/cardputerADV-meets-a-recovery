ESP32 device launcher and recovery menu.

A tiny launcher and recovery menu for ESP32-S3 devices. Currently supports the M5Stack Cardputer ADV and the M5Stack StickS3 (community beta, untested on real hardware).

Experimental. Use at your own risk.

Features

    Boots straight into your last firmware
    Install .bin files, launch, or delete firmware from two OTA slots
    Use onboard storage (SD card, or internal flash on boardless-storage devices) as a USB drive
    Cardputer ADV: Flipper port + Bruce dualboot, with their in-firmware switch buttons

Install

    Download the .bin for your device from Releases.
    Switch it off, hold G0 (boot button), plug in USB, let go.
    Open https://web.esphome.io, connect, and install the .bin.
    Press reset.

This replaces what is on the internal flash. Back up first.

Open recovery

    Cardputer ADV: hold Enter before powering on or resetting
    StickS3: hold button B (KEY2) before powering on or resetting

Controls -- Cardputer ADV (keyboard)
Key     Action
;       Up
.       Down
Enter   Select
Del     Back

Controls -- StickS3 (2 buttons)
Button  Action
A       Next item
B       Select
Hold B  Back

Limits

    Cardputer ADV: slot 1 up to 2.9 MB, slot 2 up to 3.9 MB; SD card must be FAT32; Flipper goes in slot 1 for the switch-button feature
    StickS3: slot 1 and slot 2 each up to 1.5 MB; no SD slot, so firmware files live on internal flash (drag them on over USB first); no Rename (no keyboard on this board)
