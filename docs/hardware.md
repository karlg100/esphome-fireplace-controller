# Hardware and power

## Confirmed platform

- M5Stack BASIC v2.7, SKU K001-V27, ESP32, 320 × 240 LCD, three physical keys.
- ESPHome target: `esp32dev`, ESP-IDF framework, 16 MB flash, `mipi_spi` model M5CORE, inverted colors, 40 MHz SPI; these are settings from the working prototype.
- IP5306 power-management device detected by I²C scan at 0x75. The AXP2101 configuration does not apply to this board.
- The prototype was powered by USB-C, with an internal battery for short interruptions.
- Design goal: wall-mounted controller with low-voltage wiring to the appliance and a separate power supply. Printed enclosure was planned, not finalized.

## Pin assignment (from the working YAML and serial logs)

| Signal | GPIO | Notes |
| --- | --- | --- |
| Button A (left) | 39 | Active low; external board pull-up |
| Button B (center) | 38 | Active low |
| Button C (right) | 37 | Active low |
| TFT SPI SCLK | 18 | M5CORE display |
| TFT SPI MOSI | 23 | M5CORE display |
| TFT CS | 14 | Native model default |
| TFT DC | 27 | Native model default; cannot reuse for relay |
| TFT reset | 33 | Native model default |
| Backlight PWM | 32 | LEDC, 40% idle brightness |
| I²C SDA | 21 | IP5306 |
| I²C SCL | 22 | IP5306 |
| Bench relay output | 19 | Active high in YAML; verify actual polarity/reset behavior |
| UART TX / RX | 17 / 16 | 9600 baud; reserved by historical configuration |

GPIO34–39 cannot supply internal pull-ups. Do not set INPUT_PULLUP for the three buttons.

## Brownout investigation

Observed: removing USB power initially caused the ESP32 to reboot rather than transfer seamlessly onto its battery. A **1500 µF electrolytic across the existing 5 V rail and ground** was tested by the owner; power removal/reapplication then worked without reboot. This is an empirical result on one prototype, not a guaranteed fix or a manufacturer-approved modification. The original suggestion of 2200 µF on 3.3 V was not the configuration tested.

Before reproducing the modification, have the rail, capacitor rating, polarity, inrush, power management behavior and enclosure reviewed. Test both power edges under maximum intended load and at low battery. Do not infer controller uptime alone proves the relay remains safe.

## Battery expansion

The [M5Stack Battery Module 13.2 (1500 mAh)](https://shop.m5stack.com/products/battery-module-13-2-1500mah) was considered; purchase/installation was not confirmed. Nominal 3.7 V × 1.5 Ah = 5.55 Wh. Assuming 85% conversion efficiency, approximate available energy at 5 V is 4.72 Wh, or 0.944 Ah.

| Average 5 V load | Idealized runtime |
| ---: | ---: |
| 100 mA | 9.4 h |
| 150 mA | 6.3 h |
| 200 mA | 4.7 h |
| 250 mA | 3.8 h |
| 300 mA | 3.1 h |

These estimates exclude cell aging, cutoff, converter quiescent power and variable loads; use actual current measurements to refine them. IP5306 telemetry is coarse, not laboratory capacity measurement. An external USB power bank may keep USB present asserted and therefore change backlight behavior. Do not parallel arbitrary lithium cells.

## Relay decision record

The owner initially bought a 3/3.3 V module (Amazon ASIN B07XGZSYJV); exact coil marking, input polarity, low-level switching rating and measured current were not confirmed. A later example was a standard 5 V module. Nominal examples: 0.36 W coil is 120 mA at 3 V or 72 mA at 5 V; the two consume equal coil power, despite different current.

**Preferred safety direction:** non-latching, normally-open, low-coil-power signal relay or an appliance-approved thermostat/receiver. A deenergized monostable relay is open (assuming healthy contacts); a latching relay retains state even when controller power is exhausted and must not be assumed safe from a firmware reset or capacitor pulse. A low-power reed or signal relay may be worth investigating, but verify the actual millivolt load, minimum switching rating, contact resistance, driver and manufacturer approval.

Candidates discussed, not selected or validated:
- Omron G6K / Panasonic TQ non-latching variants, or Coto/Pickering reed relays: lower coil power options.
- [DFRobot DFR0996](https://www.digikey.com/en/products/detail/dfrobot/DFR0996/18740663), [HiLetgo B00LW2VLS0](https://www.amazon.com/dp/B00LW2VLS0), Seeed Grove latching module, Electronics-Salon latching modules: considered for battery endurance, rejected as inherently fail-open solutions.
- Capacitor-assisted reset and reduced holding current were discussed experimentally, but not verified and not endorsed as appliance safety interlocks.

Conceptual architecture only:

```
Home Assistant <--> ESPHome/M5Stack (UI, timer, telemetry)
                         |
                  bench relay command
                         |
                 independent approved
                    appliance control
```

No final appliance make/model, terminal diagram, certified interface, or completed relay bench test was recorded. Use the appliance's approved controls and installer instructions. Never bypass its thermopile, pilot/flame supervision, or other safety functions. The software's flame icon represents a **heat request**, not proof of combustion.
