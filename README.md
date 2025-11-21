# POV-Poi

This repository contains firmware for a persistence-of-vision poi device.

Changes in `feature/s3-board` branch
- Add ESP32-S3 build environment (`[env:waveshare_esp32s3_dev_kit_n8r8]`) in `platformio.ini`.
- Add FastLED dependency and HSPI pin configuration for ESP32-S3.
- Fix missing includes and adapt to OneButton API.

Build (PlatformIO)

1. Install PlatformIO and required toolchain.
2. From project root run:

```powershell
pio run --environment waveshare_esp32s3_dev_kit_n8r8
```

If you want me to open a Pull Request and create a GitHub release, confirm and I'll proceed.
