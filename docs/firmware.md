# Firmware design and troubleshooting

## Behavior

The local center button starts 30 minutes; left and right adjust by 10 within 0-120. The Home Assistant slider and the `start_for` action set the remaining minutes and start heat. **Fireplace Power** turns heat on only when minutes are already set. A one-minute interval counts down and stops heat at zero.

## Screen

| Event | On USB power | On battery |
| --- | --- | --- |
| Button, USB restored | 100%, then 40% after 20 s | 100%, then off after 20 s (buttons) |
| Boot | Same as a button | Stays off |
| Motion, heat start, lockout change | 40% if the screen was off | No change |
| USB removed | | Off after 20 s |

`screen_idle_timer` restarts on every event above and when motion or heat ends. After 30 minutes it turns the screen off unless motion or heat is still active. Boot wake does not wait for Home Assistant.

## Out of Order lockout

While the lockout is on, every start path sets or keeps the timer at zero: buttons, slider, `start_for`, Power and resume after power loss. The `call_for_heat` output also turns itself off if anything else switches it on. This is a software lockout, not a safety interlock.

## Persistence

`minutes_left` and `ooo_flag` are restored globals. The lockout switch uses `restore_mode: DISABLED` so its own saved state cannot overwrite `ooo_flag` at boot. Writes are batched (`flash_write_interval: 10s`), so a power cut within about 10 seconds of a change can restore the old value.

With **Fireplace Resume After Power Loss** on, a saved timer restarts heat after Home Assistant reconnects, unless locked out.

## Common build issues

| Symptom | Resolution |
| --- | --- |
| GPIO39 does not support pullups | Use INPUT, with inverted inside pin |
| Missing ili9xxx invert_colors | Earlier driver required option; working configuration uses mipi_spi M5CORE |
| Display printf mismatch | Color precedes TextAlign in ESPHome overload |
| Noto Sans Symbols 2 glyph missing | Use Noto Emoji with U+1F525; mono foreground only |
| template number optimistic cannot be used with lambda | Use returned state and explicit publish, no optimistic |
| template number reports switch options invalid | Verify top-level YAML sections/indentation |
| Undefined TemplateSwitch/TemplateSensor references at link | Clean build files and retry; cache mismatch was suspected, not proven |
| AXP2101 I²C NACK | Use IP5306 at 0x75; not AXP2101 |
| ip5306 component not found | Use ssieb/custom_components, not M5Stack's AXP repo |
| binary_sensor.template update_interval invalid | Use state callbacks or interval edge check |
| globals storage invalid | Use restore_value, not storage, on historical ESPHome version |
| restore_state removed | Use restore_mode on ESPHome 2025.10.3 |
| Lockout or timer resets at boot | Inspect startup switch actions before assuming NVS failure |

Long display/API operation warnings were observed in serial logs (roughly 80–200 ms). Future optimization: redraw only when content changes or screen is on; measure loop delays under Wi-Fi traffic.

## Dependencies and further work

The original target was ESPHome 2025.10.3 with an ESP-IDF 5.4.2 boot log. Upgrading may change configuration options. The IP5306 dependency references a moving Git branch until a known-good commit is identified; pin an audited revision before deployment. Google font retrieval also requires network access. No complete final source export from HA was available; the owner should compare with the currently flashed YAML before replacing it.
