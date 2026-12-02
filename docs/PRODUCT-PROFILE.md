# LANBON public product profile — 2026-12-02

Protocol Core and MQTT Profile 1.0.0; HA integration 0.4.0; Python client aiolanbon 0.2.1.
Only LANBON connectivity editions are covered. Tuya editions are outside this public support scope.
Use products supplied with the factory software below. Previously sold panels are not offered an open-integration firmware upgrade or firmware download. There is no hardware revision compatibility restriction.

| Sales models | Minimum factory software | Direct HA entities and controls | MQTT Discovery |
| --- | --- | --- | --- |
| L8-HS / L8-HSU | 4.0.0 | Switch, cover or scene according to panel mode; mixed modes | Switch automatic; cover/scene manual |
| L8-HS4 / L8-HS4U | 4.0.0 | Four switches; supported curtain/mixed modes | Switch automatic; cover manual |
| L8-HD / L8-HDU | 4.0.0 | Light on/off and brightness | Manual light configuration |
| L8-HF / L8-HFU | 4.0.0 | Three-speed fan and separate light switch | Fan and switch automatic |
| L8-HB / L8-HBU | 4.0.0 | Water-heater on/off as switch | Switch automatic |
| L9-HS | 2.0.0 | Switch | Switch automatic |
| L9-HD | 2.0.0 | Light on/off and brightness | Light automatic |
| L9-HF | 2.0.0 | Three-speed fan and separate light switch | Fan and switch automatic |
| L10-HS / L10-HSU | 3.0.0 | One to four switches, or curtain open/stop/close, according to mode | Switch automatic; cover manual |
| L10-HD / L10-HDU | 3.0.0 | Light on/off and brightness | Manual light configuration |
| L10-HF / L10-HFU | 3.0.0 | Three-speed fan and separate light switch | Switch automatic; fan manual |
| L10-HB / L10-HBU | 3.0.0 | Water-heater on/off as switch | Switch automatic |

Capabilities are authoritative: inspect `/api/v1/devices` and each component's `type`, `features`, `commands` and `constraints`. A panel model does not imply all modes exist simultaneously. Component IDs in examples must be replaced by IDs returned by your panel. L8 cover position is conditional on declared capability and calibration; L10 cover supports open/stop/close without position control. Scene activation is an action, not a durable on/off state.

## Water heaters

The current L8/L10 HB/HBU product mapping advertises `switch:1` with `state.on` and `set_on` (boolean `params.on`). HA integration 0.4.0 maps this to a usable switch; MQTT Discovery publishes a switch. The generic Core component vocabulary also contains `water_heater` and `climate`, but this is not a claim of a temperature/mode entity for these products. Do not create a thermostat entity from the presence of a protocol command alone.

## Evidence boundary

The published HA package has been checked against its source and mapping tests. The manual YAML examples were schema/template checked and exercised in Home Assistant 2026.11.1 with a local MQTT broker and simulated panel: control, reverse state updates and offline recovery. A prior L10 physical switch test confirmed control and reverse state synchronization. This is not a claim that every sales model has been independently physically retested for this documentation release.
