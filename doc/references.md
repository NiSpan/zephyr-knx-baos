# References

External documents this driver is based on. All are published by
Weinzierl Engineering GmbH. Links break when the site changes, so each
entry also has the title and version as printed in the document.

## KNX BAOS Binary Protocol

The main source for the driver: every service with its byte layout,
the FT1.2 framing, server item IDs and error codes.

- Title: *Specification KNX BAOS Binary Protocol – BAOS Binary Services
  Version 2.x*, © 2024, 67 pages
- Link: <https://weinzierl.de/images/download/documents/baos/weinzierl-knx-baos-binaryprotocol-v2.pdf>
- The kBerry (838) supports protocol version **2.0**. Sections for 2.1
  (IP BAOS 777) and 2.2 (secure devices) do not apply.

| Section       | Content                                   | Used in   |
|---------------|-------------------------------------------|-----------|
| 2             | How the protocol is wrapped               | `baos.md` |
| 3.1 – 3.18    | All services, request/response/indication | `baos.md` |
| 4.1           | FT1.2 protocol                            | `ft12.md` |
| Appendix A    | Server item IDs                           | `baos.md` |
| Appendix B    | Error codes                               | `baos.md` |
| Appendix C, D | Datapoint value types, DPTs               | `baos.md` |

## KNX BAOS Starter Kit – User's Guide

Background on KNX and the modules, plus hardware details for the 838.

- Title: *KNX BAOS Starter Kit – User's Guide*, for modules 830, 832,
  838 (kBerry) and 840, © 2016 – 2021, 140 pages
- Link: <https://weinzierl.de/images/download/documents/baos/weinzierl_knx_baos_users_guide.pdf>

| Section | Content                                  | Used in       |
|---------|------------------------------------------|---------------|
| 4       | About KNX: telegrams, addressing, DPTs   | background    |
| 5.1     | BAOS protocol overview with examples     | `baos.md`     |
| 5.4     | FT1.2 protocol, physical layer           | `ft12.md`     |
| 6.4     | Kit for Raspberry Pi (838)               | `hardware.md` |
| 8.3     | Pinning of the modules                   | `hardware.md` |
| 8.8     | Reset all configurations to default      | `hardware.md` |

## KNX BAOS Module 838 kBerry – Data sheet

One page: power, connector, pin assignment, environment.

- Title: *Data sheet KNX BAOS Module 838 kBerry – KNX Module for
  Raspberry Pi*, dated 2025-01-23
- Link: <https://weinzierl.de/images/download/development/838/weinzierl-838-knx-baos-module-kberry-5208-datasheet-en.pdf>

## The world of BAOS

General overview of the BAOS family (modules, USB, IP, kTux). No byte-level
details; useful only to understand where the serial modules fit.

- Title: *The world of BAOS – Overview and applications*, 2017-07-26,
  16 pages
- Link: <https://weinzierl.de/images/download/development/82x/the_world_of_baos.pdf>
