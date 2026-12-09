## SaveEye – Home Assistant Custom Integration

**SaveEye** is a Home Assistant custom integration that exposes telemetry from SaveEye devices publishing over MQTT (for example on the `saveeye/telemetry` topic). It removes the need for manual YAML sensor definitions and is fully configurable from the Home Assistant UI.

### Features

- **UI-only configuration** via Home Assistant config flow (no YAML required).
- **MQTT-based**: subscribes to the default `saveeye/telemetry` topic.
- Creates sensor entities for key SaveEye metrics (energy, power, voltage, current, Wi‑Fi RSSI etc.).
- Installable from the **Home Assistant Marketplace** (Home Assistant 2026.11 and newer) or from HACS on older versions.

### Prerequisites

- A running Home Assistant instance.
- MQTT broker configured in Home Assistant (e.g. Mosquitto add-on).
- SaveEye device configured for **Local MQTT** via the SaveEye app, pointing to the same broker.

<!-- ha-marketplace:exclude-start -->
### Installation

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=saveeye&repository=SaveEye-HomeAssistant&category=integration)

Click the badge above. It opens this repository in the **Marketplace** of your own Home Assistant (2026.11 and newer), or in HACS on older versions, and offers to add it if it isn't listed yet. Then select **Install**.

Or add it by hand:

- **Home Assistant 2026.11 and newer:** go to **Settings → Marketplace**, add `https://github.com/saveeye/SaveEye-HomeAssistant` as a custom repository of type **Integration**, and install **SaveEye**. No restart is needed for the first install.
- **Older versions with HACS:** in HACS, add this repository as a **Custom repository** of type `Integration`, install **SaveEye**, and restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

### Configuration

[![Open your Home Assistant instance and start setting up SaveEye.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=saveeye)

- Go to **Settings → Devices & services → Add integration** and search for **SaveEye** (or click the badge above).
- Enter:
  - **Device name** – a friendly label used for the device.
  - **Serial number** – the serial number of the device you want to track (e.g., J85LH2H4).
- Finish the flow; entities will start updating as soon as telemetry messages arrive from that device.

### Updates

Updates show up under **Settings → Updates**, with the release notes. Installing an update requires a restart of Home Assistant; the Marketplace creates a repair with a restart button.

### Notes

- This integration supports tracking multiple SaveEye devices. Simply use add device under the integration, providing a different Serial Number each time.
