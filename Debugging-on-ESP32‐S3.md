* ESP32-S3 has a built-in JTAG circuitry and can be debugged without any additional chip or adapter
* PlatformIO uses the `esp-builtin` on-board debug tool [by default](https://docs.platformio.org/en/latest/boards/espressif32/esp32-s3-devkitc-1.html#debugging) when the [Espressif ESP32-S3-DevKitC-1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html#esp32-s3-devkitc-1-v1-1)-N8 (`esp32-s3-devkitc-1`) `board` is selected. See [here](https://docs.platformio.org/en/latest/plus/debugging.html#espressif) for a list of Espressif boards where PlatformIO can use on-board debug tool.

# tips for USB drivers

* see "[Configure USB Drivers](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/jtag-debugging/configure-builtin-jtag.html#configure-usb-drivers)" for Windows (WinUSB suppport for JTAG) and Linux support (udev rules)