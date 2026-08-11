# Wiring and hardware checks

## Exact connector orientation

### ESP32-POE-ISO UEXT1

![ESP32-POE-ISO UEXT1 pinout, top-side view](images/esp32-poe-iso-uext-pinout.svg)

Hold the Olimex board exactly as in Photo 1: the ESP32 module and external
antenna connector are at the top, the Ethernet jack is at the bottom, and the
UEXT key notch points toward the Ethernet jack. Looking straight down into the
UEXT header:

- **Pin 1 — 3V3:** lower-left contact, beside the board's printed `1` marker.
- **Pin 2 — GND:** upper-left contact, directly above pin 1.
- **Pin 3 — GPIO4 / ESP TX:** lower row, second contact from the left.
- **Pin 4 — GPIO36 / ESP RX:** upper row, second contact from the left.

Only the first two columns of UEXT1 are used. Pins 5–10 remain empty.

### ZAC93 Hardware 1

![ZAC93 Hardware 1 pinout, labeled-back view](images/zac93-hardware1-pinout.svg)

Hold the ZAC93 exactly as in Photo 2: the labeled back is facing you and
readable, the PCB/antenna area is above, and the female socket is below. Looking
into the jumper-entry side of that socket:

- **Pin 1 — 3V3:** upper-left hole, closest to the PCB.
- **Pin 6 — GND:** lower row, center hole.
- **Pin 8 — ZAC93 RX:** lower row, second hole from the right.
- **Pin 10 — ZAC93 TX:** lower-right hole.

The top socket row contains odd pins 1, 3, 5, 7, and 9. The bottom socket row
contains even pins 2, 4, 6, 8, and 10. This is a Hardware 1 module: physical pin
7 is labeled `PC01`, is not the Z-Wave radio Reset input, and must remain
disconnected.

## Four-wire pin map

The suggested colors keep each complete jumper visually consistent at both
ends. If different colors are used, label both ends before applying power.

| Wire | Olimex UEXT1 | ESP32 signal | Direction | ZAC93 physical pin | ZAC93 signal |
|---|---:|---|:---:|---:|---|
| Red | 1 | 3.3 V | → | 1 | 3V3 |
| Black | 2 | GND | — | 6 | GND |
| Green | 3 | GPIO4 / TX | → | 8 | RX |
| Blue | 4 | GPIO36 / RX | ← | 10 | TX |

Do not use a straight-through 10-pin cable. UEXT and the Raspberry Pi-style
ZAC93 header have different pin assignments even though both use ten positions.
Use four short **female-to-male** 2.54 mm jumper wires for the prototype: the
female ends go on the Olimex UEXT pins and the male ends enter the ZAC93 socket.

## Before applying power

1. Identify physical pin 1 on both connectors and verify connector orientation.
2. Confirm continuity for each of the four intended conductors.
3. Confirm there is no continuity between 3.3 V and GND.
4. Leave all other ZAC93 pins disconnected, especially 5 V header positions.
5. Power only the Olimex board and measure UEXT pin 1 to pin 2. Expect about
   3.3 V.
6. Remove all power before attaching the ZAC93.

## First powered test

1. Connect USB for serial logs and Ethernet without PoE, or use only PoE if the
   board cannot be double-powered safely in the chosen setup.
2. Verify Ethernet obtains a DHCP address.
3. Inspect logs for UART or proxy errors.
4. Confirm the ESPHome API stays connected for at least several minutes.
5. Only then configure Z-Wave JS to own the proxy.

Do not leave loose Dupont jumpers as the permanent installation. Once the
prototype is verified, use a keyed cable or passive adapter and provide strain
relief. Keep the ZAC93 antenna end clear of the Olimex board, Ethernet magnetics,
metal, and dense wiring. Use a non-metallic enclosure.

## Source checks

- [Olimex ESP32-POE-ISO hardware and documentation](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO-EA/open-source-hardware)
- [Olimex UEXT pin-1 orientation clarification](https://www.olimex.com/forum/index.php?topic=7959.0)
- [Zooz ZAC93 pinout and FAQ](https://www.support.getzooz.com/kb/article/1426-zac93-gpio-module-faqs/)
- [Zooz ZAC93 hardware change log](https://www.support.getzooz.com/kb/article/1389-zac93-gpio-module-change-log/)
