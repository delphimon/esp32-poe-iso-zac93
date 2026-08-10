# Home Assistant and Z-Wave JS setup

## 1. Create the ESPHome device

1. Open **ESPHome Device Builder** in Home Assistant.
2. Create a new device named `zwave-poe`, or import `zwave-poe.yaml`.
3. Add these keys to the Device Builder `secrets.yaml`:

   ```yaml
   zwave_poe__encryption_key: "YOUR-32-BYTE-BASE64-KEY"
   zwave_poe__ota_password: "YOUR-LONG-OTA-PASSWORD"
   zwave_poe__web_password: "YOUR-LONG-WEB-PASSWORD"
   ```

4. Validate and compile the configuration.
5. Install the first image over USB. OTA is available after Ethernet works.

The checked-in configuration requires ESP32 revision 3.0 and enables SRAM1 as
IRAM. It is safe for the verified ESP32-D0WD-V3 r3.0 target because the device
was USB-flashed with ESPHome 2026.7.4 and its bootloader explicitly reported
SRAM1 support. A different or older ESP32 must be checked before reusing the
same advanced settings.

## 2. Verify ESPHome before Z-Wave

Confirm all of the following before moving on:

- Ethernet has a DHCP address.
- Home Assistant discovers or accepts the encrypted ESPHome device.
- `API Status` reports connected.
- Logs remain stable without repeated boots or Ethernet reconnects.
- The ZAC93 has approximately 3.3 V between physical pins 1 and 6.

## 3. Attach Z-Wave JS

The exact screen labels can change between Home Assistant releases. In the
Z-Wave integration or Z-Wave JS UI controller setup, select the discovered
ESPHome Z-Wave proxy. If a URL is requested, use the proxy endpoint shown by
the current ESPHome/Home Assistant UI, conventionally:

```text
esphome://zwave-poe.local
```

Do not use the legacy `tcp://...:6638` URL with this configuration. It uses the
native `zwave_proxy`, not a raw TCP stream server.

Only one Z-Wave JS instance may subscribe to the controller. Stop or disconnect
any existing controller owner before assigning this proxy.

## 4. Migration caution

If the ZAC93 already contains an established Z-Wave network, back up the NVM
with your existing Z-Wave JS tooling before changing controllers or rebuilding
the Z-Wave JS configuration. The network identity lives on the ZAC93, but an
NVM backup remains the safest recovery point.

## Recovery

- If a new firmware repeatedly fails, use **Restart in Safe Mode** from Home
  Assistant or the local web interface, then upload the last known-good image.
- If Ethernet never comes up, confirm WROOM versus WROVER and the corresponding
  `GPIO17` versus `GPIO0` Ethernet clock setting.
- If Z-Wave is unavailable but Ethernet is healthy, recheck 3.3 V power and the
  crossed UART wiring: ESP TX to ZAC93 RX, and ZAC93 TX to ESP RX.
