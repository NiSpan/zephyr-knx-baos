# References

External documents this driver is based on. All are published by
Weinzierl Engineering GmbH, except the ESP32-C6 board guide from Espressif.
Links break when sites change, so each entry also has the title and version
as printed in the document.

## KNX BAOS Binary Protocol

The main source for the driver: every service with its byte layout,
the FT1.2 framing, server item IDs and error codes.

- Title: *Specification KNX BAOS Binary Protocol: BAOS Binary Services
  Version 2.x*, © 2024, 67 pages
- Link: <https://weinzierl.de/images/download/documents/baos/weinzierl-knx-baos-binaryprotocol-v2.pdf>
- The kBerry (838) supports protocol version **2.0**. Sections for 2.1
  (IP BAOS 777) and 2.2 (secure devices) do not apply.

| Section       | Content                                   | Used in   |
|---------------|-------------------------------------------|-----------|
| 2             | How the protocol is wrapped               | `baos.md` |
| 3.1 to 3.18   | All services, request/response/indication | `baos.md` |
| 4.1           | FT1.2 protocol                            | `ft12.md` |
| Appendix A    | Server item IDs                           | `baos.md` |
| Appendix B    | Error codes                               | `baos.md` |
| Appendix C, D | Datapoint value types, DPTs               | `baos.md` |

## KNX BAOS Starter Kit: User's Guide

Background on KNX and the modules, plus hardware details for the 838.

- Title: *KNX BAOS Starter Kit: User's Guide*, for modules 830, 832,
  838 (kBerry) and 840, © 2016 to 2021, 140 pages
- Link: <https://weinzierl.de/images/download/documents/baos/weinzierl_knx_baos_users_guide.pdf>

| Section | Content                                  | Used in       |
|---------|------------------------------------------|---------------|
| 4       | About KNX: telegrams, addressing, DPTs   | background    |
| 5.1     | BAOS protocol overview with examples     | `baos.md`     |
| 5.4     | FT1.2 protocol, physical layer           | `ft12.md`     |
| 6.4     | Kit for Raspberry Pi (838)               | `hardware.md` |
| 8.3     | Pinning of the modules                   | `hardware.md` |
| 8.8     | Reset all configurations to default      | `hardware.md` |

## KNX BAOS Module 838 kBerry: Data sheet

One page: power, connector, pin assignment, environment.

- Title: *Data sheet KNX BAOS Module 838 kBerry: KNX Module for
  Raspberry Pi*, dated 2025-01-23
- Link: <https://weinzierl.de/images/download/development/838/weinzierl-838-knx-baos-module-kberry-5208-datasheet-en.pdf>

## ESP32-C6-DevKitC-1 user guide

Published by Espressif. Board layout, USB ports and the header pin tables
we use for wiring.

- Title: *ESP32-C6-DevKitC-1 v1.2*, esp-dev-kits documentation (online)
- Link: <https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html#hardware-reference>
- This page is for board v1.2. Board v1.1 has its own page on the same
  site, linked from this one. The pins we use (J1 pins 1, 3, 4, 15 and
  J3 pins 2, 3) are the same on both.

| Section                          | Content              | Used in       |
|----------------------------------|----------------------|---------------|
| Hardware Reference, Header Block | J1 and J3 pin tables | `hardware.md` |

## The world of BAOS

General overview of the BAOS family (modules, USB, IP, kTux). No byte-level
details; useful only to understand where the serial modules fit.

- Title: *The world of BAOS: Overview and applications*, 2017-07-26,
  16 pages
- Link: <https://weinzierl.de/images/download/development/82x/the_world_of_baos.pdf>
