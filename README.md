# Desk Companion

Desk Companion is a compact touchscreen for Home Assistant, built with ESPHome and a Waveshare ESP32-C6 Touch LCD 1.47. It shows the time, weather, and selected Home Assistant devices and sensors in a 3D-printed desktop enclosure.

## Choose what to display

| Screen | What it shows |
| --- | --- |
| Clock | Local time and date, with optional indoor temperature and humidity |
| Weather | Current conditions, with an optional three-day forecast |
| PC Monitor | CPU and GPU temperature, usage, and power, with history graphs |
| Media Player | Playback and volume controls for up to three players |
| Curtain & A/C | Status and controls for a curtain or blind and an air conditioner |
| Bambu Printer | Print status and progress, with optional AMS details and print preview |

Each optional screen can be enabled independently. The configurator updates the swipe order and page indicators to match.

## Quick start

You’ll need the Waveshare display, a running Home Assistant instance, and ESPHome Device Builder.

1. **Open the configurator.** Download `index.html` from this repository and open it in your browser.
2. **Start with the clock and weather.** Set your time zone and choose a Home Assistant weather entity, such as `weather.home`. Indoor sensors and the three-day forecast are optional.
3. **Add the screens you want.** Enter entity IDs manually or use **Import Home Assistant entities**. The configurator includes a template to run in Home Assistant under **Developer Tools → Template**. Paste the result back into the configurator to search for entities by name or ID and see suggested matches.
4. **Export the configuration.** In **Review & download**, download the hardware YAML and the UI YAML. Place them in your ESPHome configuration directory like this:

   ```text
   esphome/
   ├── desk-companion.yaml
   ├── desk-companion/
   │   └── desk-ui.yaml
   └── secrets.yaml
   ```

5. **Set up your ESPHome secrets.** Add `wifi_ssid`, `wifi_password`, `desk_api_key`, and `desk_ap_password` to `secrets.yaml`.
6. **Validate and install.** Open ESPHome Device Builder, validate `desk-companion.yaml`, then install it on the display. Add the device to Home Assistant through the ESPHome integration.

If you enable the three-day forecast, download the Home Assistant forecast template from the configurator. Add it to Home Assistant’s `configuration.yaml` under `template:`, then use the resulting sensor ID in the **Daily forecast sensor** field.

## Privacy

The configurator runs in your browser. It generates YAML locally and requires no Home Assistant access token. Saved settings can contain your entity IDs and local Home Assistant address, so keep your personal settings and `secrets.yaml` out of the repository.

## 3D-printed enclosure

The enclosure has a separate outer shell and internal frame. Use the matching shell and frame versions when printing.

<!-- Add the MakerWorld link and assembly instructions here when published. -->

## License

The software in this repository is available under the [MIT License](LICENSE). The printable models have their own license on the model download page.
