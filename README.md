# WiFi heat pump ESPHome module (CN105)

> [!WARNING]
> This firmware and its module are not affiliated with, endorsed by, or approved by Mitsubishi Electric. Using them may void any warranties you have with Mitsubishi Electric.
>
> The official Mitsubishi Electric app needs the factory WiFi interface. This module is for local smart home control and is not intended to provide OEM functionality.

ESPHome firmware for a WiFi heat pump module that plugs into the CN105 port of Mitsubishi Electric indoor units. It's a local alternative to the official WiFi interface (MAC-578IF2-E), and Home Assistant controls the heat pump over your own network.

Buy the module ready to plug in:
https://lagomcontrol.com.au/product/heat-pump-module-cn105/

There's also a [Zigbee version](https://github.com/lagomcontrol/esphome_zigbee_heatpump_module).

## Features
- Climate card: off, heat, cool, auto, dry and fan only, target temperature (16 to 31 °C), fan speed (auto, quiet, low, medium, middle, high) and swing
- Vertical and horizontal vane position
- Two-way sync: changes made with the remote show up in Home Assistant
- Outside air temperature, input power, energy use, runtime hours and i-See sensor, on units that report them
- Remote temperature input, so a better-placed sensor can drive the unit
- Local web page
- WiFi signal sensor

## Hardware
- ESP32-S3 Super Mini (4 MB flash)
- Custom adaptor PCB
- CN105 cable: 5-core cable with a JST PA 5-pin plug (PAP-05V-S) for the heat pump's CN105 port and a 5-pin JST plug for the adaptor PCB
- CN105 on the TX and RX pads, TX GPIO43 and RX GPIO44 at 2400 baud. Logs go out over USB

For another ESP32-S3 board, change `hp_tx_pin` and `hp_rx_pin` at the top of the YAML.

## Setup
1. Turn off power to the heat pump, plug the module into the CN105 port and turn the power back on.
2. Join the `Heat Pump ESP` WiFi hotspot from your phone. The setup page opens: pick your 2.4 GHz WiFi network and enter its password. If the page doesn't open, go to `http://192.168.4.1`.
3. Home Assistant discovers the module as `heatpump-xxxxxx`, where the end of the name comes from the module's MAC address. Add it, and Home Assistant sets up the encryption key for you.

To move it to a different network, hold BOOT for 5 seconds. It clears its WiFi details and opens the hotspot again.

The local web page and WiFi updates have no password, so keep the module on a network you trust.

## Flashing
Download the factory image from [Releases](../../releases) and flash it at offset `0x0` with [ESPHome Web](https://web.esphome.io) or esptool:

```bash
esptool --chip esp32s3 -p /dev/ttyACM0 -b 921600 write-flash 0x0 heatpump_wifi_factory_1.0.0.bin
```

To build it yourself, use ESPHome 2026.11.1 or newer:

```bash
esphome compile lagom-heatpump-wifi.yaml
```

The CN105 component is pulled from GitHub at a pinned commit.

## Remote temperature
Set the Remote Temperature number from a Home Assistant automation to use another sensor's reading. Send it at least every 30 minutes, or the unit falls back to its own sensor. Set it to 0 to use the unit's own sensor.

## Tested with
- MSZ-AP71VGKD2 and Home Assistant: setup, live readings and fan speed control

## Known issues
- Compressor Frequency reports 0 on the unit we tested

## License

Released under the GNU General Public License v3.0, see [LICENSE](LICENSE). The firmware builds on ESPHome, whose C++ runtime is also GPLv3. The CN105 component is BSD-2-Clause.

## Credits

CN105 protocol and ESPHome climate component:
- https://github.com/MitsubishiCN105ESPHome/MitsubishiCN105ESPHome
- https://github.com/SwiCago/HeatPump
