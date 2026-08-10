# Wiring and hardware checks

## Pin map

```text
Olimex ESP32-POE-ISO UEXT                Zooz ZAC93 Hardware 1

pin 1   3V3  --------------------------> physical pin 1   3V3
pin 2   GND  --------------------------> physical pin 6   GND
pin 3   GPIO4 / TX --------------------> physical pin 8   RX
pin 4   GPIO36 / RX <------------------- physical pin 10  TX

                                             pin 7: no connection
```

Do not use a straight-through 10-pin cable. UEXT and the Raspberry Pi-style
ZAC93 header have different pin assignments even though both use ten positions.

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
