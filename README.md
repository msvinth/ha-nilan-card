# Nilan HMI Card

A Home Assistant Lovelace custom card that replicates the **Nilan CTS602 HMI** front screen, with live values for every slot on the panel.

<p align="center">
  <img src="img/screenshot.png" alt="Nilan HMI Card showing AIR compressor arrows, heater and outdoor fan indicators, and a filter change reminder" width="380" />
  <br />
  <em>Sample readings. The outdoor fan icon requires a separate fan sensor.</em>
</p>

Designed for users running the [Genvex Connect](https://github.com/superrob/genvexconnect) HACS integration on a Nilan Compact P (or similar Nilan/Genvex unit), but works with any entity set you wire up via the visual editor.

> Note: This project is not affiliated with Nilan A/S. All trademarks belong to their respective owners.

## Features

- Faithful SVG rendering of the original Nilan HMI screen with live HA overlays.
- All ~40 Genvex Connect entities supported as optional slots.
- **Visual editor** with one-click "auto-fill from device" for any Genvex Connect device.
- Tap any value to open the standard `more-info` dialog.
- Tap the **menu icon** to open a controls popup (target temperature, hot-water target, fan level, antilegionella, cooling priority, ...).
- Tap the **alarm icon** to see the active alarm list.
- Operation-icon strip (compressor, heat, cool, hot-water, defrost, stop, user program, week program, el-supplement) driven by configurable state maps.
- Separate AIR outdoor compressor and defrost indicators beside the alarm triangle.
- Per-slot overrides: label, unit, decimals, color, icon, thresholds, custom tap actions.
- English and Danish localisation.
- All assets bundled inside the JS file — install one file, done.

## Installation

### HACS (recommended)

1. In HACS, open the menu and add a custom repository:
   - URL: `https://github.com/msvinth/ha-nilan-card`
   - Category: `Dashboard`
2. Install **Nilan HMI Card**.
3. Refresh the dashboard. The resource is registered automatically by HACS.

[![Open your Home Assistant instance and open a repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=msvinth&repository=ha-nilan-card&category=plugin)

### Manual

1. Download `nilan-hmi-card.js` from the [latest release](https://github.com/msvinth/ha-nilan-card/releases).
2. Copy it to `<config>/www/`.
3. Add a Lovelace resource: URL `/local/nilan-hmi-card.js`, type `module`.

## Usage

In the dashboard, click **Add card → Custom: Nilan HMI Card**. Then in the visual editor:

1. Open the **General** section and pick your Genvex Connect device under **Source device** — entities are populated automatically.
2. Adjust slot visibility, labels, or behavior in the other sections.

### Reading the panel

- **Four arrows** (`air_compressor`): by default the arrows follow `heatpump`. This flag can stay on when AIR stops, so the card hides the arrows when `heatpump_operation_state` is `state_10` (stop) **and** `heatpump_capacity` reads 0%. Configure both sensors for this check. Zero capacity alone can also occur during startup. Custom entity and state mappings take precedence.
- **Circle** (`compressor`): the ventilation compressor is inferred from cooling or hot-water modes (`state_8`, `state_9`, `state_11`). Heating with hot water (`state_17`) shows the shower but does not by itself establish compressor activity. If you have a direct ventilation compressor sensor, set `operation_icons.mapping.compressor.entity` to it and `on_states` to `['on']`.
- **Boxed defrost** (`air_defrost`): the outdoor unit is de-icing (`heatpump_operation_state` 11–13). State 5 means heating. **Unboxed defrost** (`defrost`) uses ventilation `status` 13. If you use a custom `operation_icons.order`, include the new AIR IDs to display them.
- **Bottom left, outside the house**: one frame holds the red bolt for supplementary central heating (`heating_element`) above the outdoor fan. The fan appears only if you assign a separate `air_fan` binary sensor. Genvex Connect 1.5.4 does not expose this reading for Compact P. The supply and extract fan levels are for indoor ventilation.
- **White tank bolt**: assign `hotwater_heating_element` for domestic hot water. With an AIR entity configured (`heatpump`, `heatpump_operation_state`, `temperature_heatpump_outdoor` or `air_fan`), the card no longer treats the central heater as the tank heater. Without these entities, `heating_element` still works as the tank heater.
- **Upper-right temperature**: Compact P discharge air at T6 (`temperature_evaporator`). If not configured, the card uses `temperature_exhaust_air` (T4, at the exchanger).
- **Radiator**: supply (after condenser) above return (before condenser).
- **Precision**: air and radiator temperatures default to one decimal place. Hot water and humidity use whole numbers. Set `slots.<slot>.decimals` to `0` for whole degrees or `1` for tenths.

See [Nilan's AIR icon key, page 12](https://www.nilan.dk/Files/Files/Dansk/Downloads/5.%20Brugervejledninger/B24%20Compact%20P2%20AIR%20DK.pdf#page=12) and the [DHW AIR9 fan and heater diagram, page 5](https://www.nilan.dk/Files/Files/Dansk/Downloads/5.%20Brugervejledninger/B24%20DHW%20AIR9%20DK.pdf#page=5) (Danish).

### Minimal YAML (advanced)

Most users should stick with the visual editor above and pick their Genvex Connect device — it wires up every slot automatically. The YAML below is only an alternative for users who prefer hand-editing their dashboard or need to override individual entities.

```yaml
type: custom:nilan-hmi-card
entities:
  temperature_room: sensor.nilan_temperature_room
  temperature_supply_air: sensor.nilan_temperature_supply_air
  temperature_outside_air: sensor.nilan_temperature_outside_air
  temperature_evaporator: sensor.nilan_temperature_evaporator
  temperature_exhaust_air: sensor.nilan_temperature_exhaust_air
  humidity: sensor.nilan_humidity
  temperature_hotwater_top: sensor.nilan_temperature_hotwater_top
  fan_level_supply: sensor.nilan_fan_level_supply
  active_alarm_count: sensor.nilan_active_alarm_count
  active_alarm_list: sensor.nilan_active_alarm_list
  status: sensor.nilan_status
  heatpump_operation_state: sensor.nilan_heatpump_operation_state
  heatpump_capacity: sensor.nilan_heatpump_actual_capacity
  heatpump: binary_sensor.nilan_heatpump
  bypass: binary_sensor.nilan_bypass
  heating_element: binary_sensor.nilan_heatpump_heating_element
  climate: climate.nilan_ventilation
  temperature_target: number.nilan_temperature_target
  hotwater_temperature_target: number.nilan_hotwater_temperature_target
  fan_level: select.nilan_fan_level
```

All options are exposed in the visual editor with inline labels and helpers — start there and only hand-edit YAML if you need something the UI doesn't cover.

## Development

```sh
npm install
npm run dev     # rollup watch + dev server on :5000
npm run build   # production bundle to dist/nilan-hmi-card.js
npm run lint
```

To test against a real HA instance, register the dev server URL as a Lovelace resource: `http://<your-machine>:5000/nilan-hmi-card.js`.

## License

MIT — see [LICENSE](LICENSE).
