# Home Assistant integration

Add the device under **Settings → Devices & services → ESPHome** once flashed. Enter the local API encryption key if requested. Exact entity IDs depend on discovery and naming history; confirm in Developer Tools before using examples.

| Entity name | Domain | Purpose |
| --- | --- | --- |
| Fireplace Power | switch | Starts heat if minutes are already set; immediate stop |
| Fireplace Out Of Order | switch | Maintenance lockout; blocks every start and persists across reboots |
| Fireplace Minutes | number | 0–120 minute slider, step 1; setting nonzero requests heat |
| Fireplace Minutes Remaining | sensor | Active remaining minutes, published on change |
| Fireplace Resume After Power Loss | switch | Allow a saved timer to restart heat after power loss (off by default) |
| Display Backlight | light | Manual brightness/on/off; autonomous screen policy also applies |
| M5 Basic Battery % | sensor | Coarse IP5306 charge estimate |
| M5 Basic USB Power | binary_sensor | External-power flag |
| M5 Basic Charge Full | binary_sensor | Charge-full flag |
| Stove WiFi RSSI | sensor | Wi-Fi signal |
| Stove Uptime (s) | sensor | Uptime for power-loss tests |
| Stove Status | binary_sensor | Connected / disconnected |
| Stove Reset Reason | sensor (diagnostic) | Why the board last restarted |
| Gas Stove Controller Reboot | button | Restart |
| Gas Stove Controller Safe Reboot | button | Save the timer and stop bench output before restart |

The firmware consumes `sensor.basement_temperature`, `binary_sensor.basement_motion` and `binary_sensor.mountain_house_motion`. Change these IDs in the YAML if yours differ.

## Example bench dashboard

Replace the example IDs with the ones discovered by your instance.

```yaml
type: entities
title: Fireplace bench controller
entities:
  - switch.gas_stove_controller_fireplace_out_of_order
  - switch.gas_stove_controller_fireplace_power
  - number.gas_stove_controller_fireplace_minutes
  - sensor.gas_stove_controller_fireplace_minutes_remaining
  - switch.gas_stove_controller_fireplace_resume_after_power_loss
  - light.gas_stove_controller_display_backlight
  - sensor.gas_stove_controller_m5_basic_battery
  - binary_sensor.gas_stove_controller_m5_basic_usb_power
```

## Timed services

The original ESPHome API defines `start_for` (integer minutes) and `stop`. In HA, confirm the generated action names under Developer Tools. Typical names:

```yaml
action: esphome.gas_stove_controller_start_for
data:
  minutes: 45
```

```yaml
action: esphome.gas_stove_controller_stop
```

These are development examples only. Keep remote control restricted to authorized administrators.

## Backup heat

A HA Generic Thermostat using the basement sensor and remote power switch was discussed for emergency backup heat. It was not implemented or verified; it can issue repeated starts, has dependencies on HA and sensor freshness, and must not substitute for independent appliance-approved temperature control and safety limits. Leave automatic heating disabled until a qualified installer has confirmed the final design and all fault cases have been evaluated.
