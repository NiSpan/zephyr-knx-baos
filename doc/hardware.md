# Hardware

The hardware used to develop and test the driver, and how it's wired. If
you want to reproduce a test, this is the setup it ran on.

## 1. Overview

```
            LAN (ETS)
                |
        +---------------+
        | ABB IPR/S     |
        | 3.1.1         |  IP router
        +---------------+
                |
   KNX bus  ====+=================+=========  (29 V, red/black)
                |                 |
        +---------------+  +---------------+
        | Theben        |  | kBerry 838    |
        | PS 160 mA     |  | BAOS module   |
        +---------------+  +---------------+
          power supply            | UART 19200 8E1
                                  | (4 wires)
                           +---------------+
                           | ESP32-C6      |
                           | DevKitC-1     |
                           +---------------+
                                  | USB
                                 PC
```

The power supply feeds the KNX bus. The kBerry and the IP router sit on
that bus. ETS on the PC talks to the bus through the IP router over the
network, so we can configure the kBerry without unplugging anything. The
ESP32-C6 talks to the kBerry over UART and to the PC over USB for flashing
and the console.

## 2. KNX BAOS Module 838 kBerry

Made for the Raspberry Pi, but it's just a UART device, so any MCU works.

| Item          | Value                                                       |
|---------------|-------------------------------------------------------------|
| Article no.   | 5208                                                        |
| KNX side      | KNX TP, red/black plug, powered from the bus (3 mA)         |
| Host side     | UART, FT1.2, 19200 or 115200 baud, 8E1                      |
| Host power    | 3.3 V from the host, only for the isolated UART side        |
| Isolation     | yes, the host side is galvanically isolated from KNX        |
| Protocols     | BAOS protocol V2 (version 2.0), cEMI                        |
| Limits        | up to 1000 group objects, about 70 kB of parameter space    |
| On board      | programming button and LED, status LEDs for power, KNX and host connection |

Two things follow from this:

- Without KNX bus power the module is dead. The 3.3 V from our board only
  powers the optocouplers on the UART side, not the module itself. If
  nothing answers on the UART, check the bus first.
- Because of the isolation, the KNX bus and our board's GND are not
  connected. Don't connect them.

The UART pins are 3.3 V logic, which fits the ESP32-C6 directly. Never
connect a real RS-232 port (±12 V) to it.

(Data sheet. Guide §8.2, §8.3)

## 3. kBerry host connector

The host connector is a 26 pin female header that plugs onto the first 26
pins of a Raspberry Pi header. It uses the Raspberry Pi numbering: pin 1 is
marked on the board, odd pins are in one row and even pins in the other.

Only four pins are used:

| kBerry pin | Signal | Direction            | Where on the header          | Raspberry Pi pin name |
|------------|--------|----------------------|------------------------------|-----------------------|
| 1          | VCC    | 3.3 V into kBerry    | odd row, 1st (marked `1`)    | 3V3                   |
| 6          | GND    |                      | even row, 3rd                | GND                   |
| 8          | RX     | data into kBerry     | even row, 4th                | GPIO14 (TXD)          |
| 10         | TX     | data out of kBerry   | even row, 5th                | GPIO15 (RXD)          |

The odd row is the one with pin 1. The even row is next to it, closer to
the board edge. Count positions from the end where pin 1 is.

RX and TX are named from the kBerry's point of view. So our TX goes to its
RX (pin 8), and its TX (pin 10) goes to our RX.

Watch out with pin 2: on a Raspberry Pi it is 5 V. GND is pin 6.

(Data sheet, "PIN assignment")

## 4. ESP32-C6 DevKitC-1

| Item                 | Value                                      |
|----------------------|--------------------------------------------|
| Board                | ESP32-C6-DevKitC-1 v1.2                    |
| Zephyr board target  | `esp32c6_devkitc/esp32c6/hpcore`           |
| Logic level          | 3.3 V                                      |

The board has two USB ports:

- **UART**: goes through a USB to serial chip to UART0 (GPIO16 TX,
  GPIO17 RX). Zephyr uses UART0 for the console and the shell, so this is
  the port to open a terminal on.
- **USB**: the chip's own USB port. Also works for flashing and debugging.

UART0 is taken by the console, so the kBerry gets UART1.

(ESP32-C6-DevKitC-1 user guide)

## 5. Wiring kBerry to ESP32-C6

All four wires go to header J1 on the ESP32-C6 board, the row with 3V3 at
pin 1. Pin numbers count from the 3V3 end.

| kBerry pin | Signal | ESP32-C6 J1 pin | ESP32-C6 name | Role      |
|------------|--------|-----------------|---------------|-----------|
| 1          | VCC    | 1               | 3V3           | power     |
| 6          | GND    | 15              | G             | ground    |
| 8          | RX     | 3               | GPIO4         | UART1 TX  |
| 10         | TX     | 4               | GPIO5         | UART1 RX  |

These are the same GPIOs the earlier ESP-IDF attempt used.

GPIO4 and GPIO5 are also strapping pins (MTMS and MTDI), which the chip
reads once at reset. The earlier setup booted fine with the kBerry
attached, so this doesn't seem to be a problem. If the board ever fails to
boot with the kBerry connected, this is the first thing to check.

*(Unverified: wiring not yet tested with the Zephyr probe app.)*

(ESP32-C6-DevKitC-1 user guide, "Header Block")

## 6. KNX installation

| Device           | Type                  | Role                                     |
|------------------|-----------------------|------------------------------------------|
| Power supply     | Theben PS 160 mA      | Powers the KNX bus, has the choke built in |
| IP router        | ABB IPR/S 3.1.1       | Connects the bus to the LAN, used by ETS |
| BAOS module      | Weinzierl kBerry 838  | The device we write the driver for       |

The IP router lets ETS reach the bus over the network (KNXnet/IP). We need
ETS to give the kBerry an individual address and to link its datapoints to
group addresses. Reading server items works without ETS.

When connecting the kBerry to the bus, mind the polarity: red is +,
black is −.

## 7. Factory reset of the kBerry

If the module's configuration gets messed up and ETS can't fix it:

1. Unplug the KNX bus from the kBerry for a few seconds.
2. Hold down the programming button and plug the bus back in.
3. Keep holding for at least 3 seconds, then release.

The programming LED flashes briefly. About 3 seconds later the module is
running again with everything set back to default. Its individual address
is then 15.15.255.

(Guide §8.8)

## 8. Status LEDs

The kBerry has three status LEDs, labelled Power, KNX and Host. What we
saw with the module on the bus:

| LED   | Colour        | Behaviour                                                     |
|-------|---------------|---------------------------------------------------------------|
| Power | green         | always on while the KNX bus is connected                      |
| KNX   | orange/yellow | flashes when a telegram passes on the bus                     |
| Host  |               | off most of the time, lights up briefly when the programming button is pressed |

The Host LED shows traffic on the UART. Pressing the programming button
changes the programming mode, and the module reports that to the host with
a ServerItem.Ind (server item 15). That frame is what makes the LED flash.
So during our tests it should flash with every frame the module sends us.
*(Confirm once the probe app runs.)*

So if Power is off, the bus isn't powered or connected. If Host never
flashes during our tests, the UART side has a problem (wiring, 3.3 V, or
the module not sending).

## 9. Open points

- Confirm what the Host LED shows once UART traffic is running.
