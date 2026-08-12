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

## 4. Choose one Z-Wave JS owner

Use the official **Z-Wave JS** app for this deployment. Enable **Start on boot**
and **Watchdog** on its app information page. The feature-rich management UI is
included with the official app; a second Z-Wave JS UI app is unnecessary and
must not be started against the same controller.

If a retired Z-Wave JS UI app contains data for another controller, download
its store backup before uninstalling it. Do not import that store into this
network unless you are intentionally migrating the old controller and have
verified its security keys and Home ID.

## 5. Backups and keys

Home Assistant's system backup and the controller NVM backup protect different
parts of the installation. Keep both:

1. In **Settings > Z-Wave**, select **Download** under **Download backup**.
2. Verify that the downloaded NVM file is non-empty and store a copy outside
   Home Assistant.
3. In **Settings > Apps > Z-Wave JS > Configuration**, copy the S0 and S2
   security keys into a password manager or another encrypted backup.
4. Keep regular Home Assistant system backups that include the Z-Wave JS app.

Create a new NVM backup after adding or removing devices and before controller
firmware updates, adapter migrations, or resets. An NVM backup briefly suspends
radio activity, so do it intentionally rather than on a high-frequency schedule.

## 6. Monitoring

Enable an alert if the ESPHome `API Status` entity is unavailable or off for
five minutes. A minimal Home Assistant automation is:

```yaml
alias: Z-Wave PoE unavailable
description: Notify when the ESPHome Z-Wave proxy has been offline for 5 minutes
triggers:
  - trigger: state
    entity_id: binary_sensor.networking_z_wave_poe_api_status
    to: "off"
    for: "00:05:00"
  - trigger: state
    entity_id: binary_sensor.networking_z_wave_poe_api_status
    to: unavailable
    for: "00:05:00"
actions:
  - action: persistent_notification.create
    data:
      title: Z-Wave controller unavailable
      message: The Z-Wave PoE proxy has been offline for at least five minutes.
mode: single
```

Entity IDs can differ if the device was renamed. Select the ESPHome `API
Status` entity in the automation editor instead of assuming the example ID.
The heap diagnostics remain disabled by default; inspect them during a burn-in
or troubleshooting session rather than adding them to long-term recorder data.

## 7. Migration caution

If the ZAC93 already contains an established Z-Wave network, back up the NVM
with your existing Z-Wave JS tooling before changing controllers or rebuilding
the Z-Wave JS configuration. The network identity lives on the ZAC93, but an
NVM backup remains the safest recovery point.

## Recovery

- If a new firmware repeatedly fails, use **Restart in Safe Mode** from Home
  Assistant or the local web interface, then upload the last known-good image
  with native ESPHome OTA. A USB installation remains the last-resort recovery
  method.
- If Ethernet never comes up, confirm WROOM versus WROVER and the corresponding
  `GPIO17` versus `GPIO0` Ethernet clock setting.
- If Z-Wave is unavailable but Ethernet is healthy, recheck 3.3 V power and the
  crossed UART wiring: ESP TX to ZAC93 RX, and ZAC93 TX to ESP RX.
