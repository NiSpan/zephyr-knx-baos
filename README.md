# zephyr-knx-baos

Zephyr RTOS driver for Weinzierl KNX BAOS modules (e.g. the kBerry / BAOS 838),
connected over UART using the FT1.2 protocol.

Status: early development.

## Layout

| Path               | What                                                 |
|--------------------|------------------------------------------------------|
| `zephyr/module.yml`| Makes this repository a Zephyr module                |
| `app/`             | Development/test application                         |
| `west.yml`         | Manifest for a standalone workspace (Zephyr v4.5.0)  |

## Build

Inside an existing Zephyr workspace that contains this repository:

    west build -b esp32c6_devkitc/esp32c6/hpcore zephyr-knx-baos/app

## License

Apache-2.0, see `LICENSE`.
