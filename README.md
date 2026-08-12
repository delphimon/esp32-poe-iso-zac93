# ESP32-POE-ISO ZAC93 Z-Wave Proxy

An Ethernet and isolated-PoE Z-Wave controller built from an Olimex
ESP32-POE-ISO and a Zooz ZAC93 800-series/LR GPIO module. ESPHome's native
`zwave_proxy` carries Z-Wave frames to Z-Wave JS over the encrypted ESPHome
API.

> **Project status:** firmware 1.1.0 is deployed on the target ESP32-POE-ISO.
> The four-wire ZAC93 Hardware 1 connection, encrypted ESPHome proxy, and
> official Home Assistant Z-Wave JS app have been verified together on real
> hardware. The ZAC93 is running firmware 2.20 / SDK 7.23.2 in USA Long Range
> mode.

## Why this design

- IEEE 802.3af PoE with 3000 VDC galvanic isolation
- Wired Ethernet for stable Z-Wave proxy latency
- Four-wire, 3.3 V UEXT-to-ZAC93 connection with no level shifter
- Encrypted ESPHome API and password-protected OTA
- Local authenticated diagnostics and safe-mode recovery
- Native password-protected OTA; no browser-based firmware upload endpoint
- Health diagnostics without high-frequency Home Assistant recorder traffic

## Hardware

- Olimex ESP32-POE-ISO with an ESP32-WROOM module
- Zooz ZAC93 Hardware 1
- Four short female-to-male 2.54 mm jumper wires for initial testing
- PoE switch or IEEE 802.3af injector
- Data-capable USB cable for the first flash
- Multimeter for the pre-power wiring check

If the Olimex module says **WROVER** instead of **WROOM**, change the Ethernet
clock pin in `zwave-poe.yaml` from `GPIO17` to `GPIO0` before compiling.

This configuration intentionally requires ESP32 silicon revision 3.0 and uses
SRAM1 as additional IRAM. The deployed ESP32-D0WD-V3 was identified as revision
3.0, and its ESP-IDF 5.5.5 bootloader reported SRAM1 support. Remove those two
options before building for an older ESP32 or a device whose bootloader has not
been updated by a recent USB installation.

## Wiring

The connector diagrams below use the same physical orientation as the supplied
photos. See [the complete illustrated wiring guide](docs/wiring.md) before
applying power.

![ESP32-POE-ISO UEXT1 pinout](docs/images/esp32-poe-iso-uext-pinout.svg)

![ZAC93 Hardware 1 connector pinout](docs/images/zac93-hardware1-pinout.svg)

| Olimex UEXT | ESP32 signal | Direction | ZAC93 physical pin | ZAC93 signal |
|---:|---|:---:|---:|---|
| 1 | 3.3 V | → | 1 | 3V3 |
| 2 | GND | → | 6 | GND |
| 3 | GPIO4 / TX | → | 8 | RX |
| 4 | GPIO36 / RX | ← | 10 | TX |

TX and RX cross. Never connect 5 V. Leave ZAC93 pin 7 disconnected on Hardware
1. See [the complete wiring and pre-power checks](docs/wiring.md).

## Install

1. Confirm the Olimex module is WROOM and disconnect all power.
2. Connect the four wires exactly as shown above.
3. Before attaching the ZAC93, confirm approximately 3.3 V between UEXT pins 1
   and 2, then remove power again.
4. Copy the secret template and replace every placeholder:

   ```sh
   cp secrets.example.yaml secrets.yaml
   openssl rand -base64 32
   ```

5. In ESPHome Device Builder, create or import `zwave-poe.yaml`, add the four
   secret values to its `secrets.yaml`, validate, compile, and install the first
   image over USB.
6. Connect Ethernet/PoE and verify DHCP, API connectivity, and stable logs.
7. Add the ESPHome device to Home Assistant, then select its Z-Wave proxy as the
   controller in Z-Wave JS.

See [Home Assistant and Z-Wave JS setup](docs/home-assistant.md) for the full
sequence, backup policy, validation record, monitoring, and recovery notes.

## Local validation

With ESPHome 2026.7.4 installed:

```sh
cp secrets.example.yaml secrets.yaml
esphome config zwave-poe.yaml
esphome compile zwave-poe.yaml
```

## Security notes

- Never commit `secrets.yaml`; it is ignored by Git.
- Keep the device web interface on a trusted, segmented LAN and do not expose
  port 80 to the internet.
- Firmware uploads use only native ESPHome OTA. The local web page does not
  accept firmware uploads.
- Give this device a DHCP reservation instead of embedding a fixed address.
- Only one Z-Wave JS client may own the proxy at a time.

## Verified deployment

| Component | Verified version or state |
|---|---|
| Project firmware | 1.1.0 |
| ESPHome | 2026.7.4 |
| ESP-IDF | 5.5.5 |
| ESP32 | ESP32-D0WD-V3 revision 3.0 |
| ZAC93 | Hardware 1, firmware 2.20, SDK 7.23.2 |
| Z-Wave region | USA Long Range |
| Home Assistant owner | Official Z-Wave JS app |

The deployment-specific API key, passwords, network security keys, Home ID,
IP address, and MAC address are intentionally not published.

## Maintenance

- Enable **Start on boot** and **Watchdog** for the official Z-Wave JS app.
- Keep only one active Z-Wave JS server for this controller.
- Download an NVM backup after adding or removing devices and before controller
  firmware updates, migrations, or resets. Store it outside Home Assistant.
- Keep the Z-Wave S0/S2 security keys in a separate secure backup.
- Reserve the device's DHCP address and alert if the ESPHome API is unavailable
  for more than five minutes.

See [Home Assistant and Z-Wave JS setup](docs/home-assistant.md) for the exact
backup and recovery procedure.

## References

- [ESPHome Z-Wave Proxy](https://esphome.io/components/zwave_proxy/)
- [ESPHome Ethernet configuration](https://esphome.io/components/ethernet/)
- [ESPHome Web Server](https://esphome.io/components/web_server/)
- [Olimex ESP32-POE-ISO hardware](https://github.com/OLIMEX/ESP32-POE-ISO)
- [Zooz ZAC93 documentation](https://www.support.getzooz.com/kb/article/1158-zac93-800-long-range-gpio-module-documentation/)
