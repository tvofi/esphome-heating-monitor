# ESPHome heating monitor for Rotenso Windmi

> ⚠️ **Experimental and AI-assisted.** This project was built with substantial help from AI tools and is not tested beyond one home setup. It is provided as is, with no warranty and no liability. Read [DISCLAIMER.md](DISCLAIMER.md) before using it.

An ESPHome configuration for an ESP32 that:

- reads a **Rotenso Windmi** (GCHV/Giwee monoblock) heat pump over **Modbus RTU** (RS485, 9600 8N1, address 11), and can set its mode, setpoints and heating curve
- measures **circuit flow** with a YF-B10 hall-effect flow sensor
- measures **flue temperature** with a type K thermocouple (MAX6675)
- measures **tank and return temperatures** with DS18B20 probes

Everything shows up in Home Assistant via the native ESPHome API.

## Repository contents

| File | What it is |
|---|---|
| [`heating-monitor.yaml`](heating-monitor.yaml) | ESPHome device configuration |
| [`secrets.yaml.example`](secrets.yaml.example) | Template for your secrets |
| [`docs/diy-guide.md`](docs/diy-guide.md) | Full build guide: parts, wiring, installation, commissioning, DIP switches, troubleshooting |
| [`docs/images/`](docs/images/) | Diagrams used in the guide |
| [`DISCLAIMER.md`](DISCLAIMER.md) | Safety, liability and affiliation notice |
| [`LICENSE`](LICENSE) | MIT License |

## Quick start

1. Build and wire the hardware as described in the [DIY guide](docs/diy-guide.md).
2. Copy the secrets template and fill it in:
   ```bash
   cp secrets.yaml.example secrets.yaml
   ```
3. Check the `substitutions:` at the top of `heating-monitor.yaml` (Modbus address, flow sensor constants, DS18B20 addresses).
4. Flash the ESP32:
   ```bash
   esphome run heating-monitor.yaml
   ```
5. After the first boot, read the DS18B20 addresses from the log, put them in `tank_addr` and `return_addr`, and flash again.
6. Adopt the device in Home Assistant.

## Safety

Mains-voltage work belongs to a licensed electrician. Writing heat pump registers or changing DIP switches can damage the unit and void its warranty. See [DISCLAIMER.md](DISCLAIMER.md).

## Contributing

Issues and pull requests are welcome, especially register corrections and verified wiring details for other Windmi models.

## License

[MIT](LICENSE). Not affiliated with Rotenso, Giwee/GCHV, ESPHome or Home Assistant. All trademarks belong to their owners.
