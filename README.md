# WiFi heat pump ESPHome module (CN105)

> [!WARNING]
> This firmware and its module are not affiliated with, endorsed by, or approved by Mitsubishi Electric. Using them may void any warranties you have with Mitsubishi Electric.
>
> The official Mitsubishi Electric app needs the factory WiFi interface. This module is for local smart home control and is not intended to provide OEM functionality.

This is the ESPHome firmware for our WiFi heat pump module. It's compatible with Mitsubishi Electric heat pumps that have a CN105 port. The module plugs into that port on the indoor unit, and Home Assistant runs the heat pump over your own network.

If you'd rather not build one, you can buy it ready to plug in:
https://lagomcontrol.com.au/product/heat-pump-module-cn105/

We make a [Zigbee version](https://github.com/lagomcontrol/esphome_zigbee_heatpump_module) as well.

## Features
- Climate card: off, heat, cool, auto, dry and fan only, target temperature (16 to 31 °C), fan speed (auto, quiet, low, medium, middle, high) and swing
- Vertical and horizontal vane position
- Changes made with the remote show up in Home Assistant
- Outside air temperature, input power, energy use, runtime hours and i-See sensor, on units that report them
- Room temperature from another sensor, for when the one in the unit isn't in a good spot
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

If you change WiFi networks, hold BOOT for 5 seconds. The module forgets the old one and opens its hotspot again.

The web page and WiFi updates don't have a password, so keep the module on a network you trust.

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
If you have a better sensor in the room, use a Home Assistant automation to send its reading to the Remote Temperature number. Send it at least every 30 minutes, or the heat pump goes back to its own sensor. Set it to 0 to use the unit's own sensor.

## Tested with
We tested this on an MSZ-AP71VGKD2. Setup, the live readings and changing the fan speed all work from Home Assistant. We haven't been through every mode and vane position on this version yet, so open an issue if something's off.

## Known issues
Compressor Frequency reads 0 on our unit.

## License

Released under the GNU General Public License v3.0, see [LICENSE](LICENSE). The firmware builds on ESPHome, whose C++ runtime is also GPLv3. The CN105 component is BSD-2-Clause.

## Credits

The CN105 protocol work and the ESPHome climate component are from:
- https://github.com/MitsubishiCN105ESPHome/MitsubishiCN105ESPHome
- https://github.com/SwiCago/HeatPump
