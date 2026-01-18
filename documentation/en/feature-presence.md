# Presence / Absence Management

- [Presence / Absence Management](#presence--absence-management)
  - [Configure Presence (or Absence)](#configure-presence-or-absence)
  - [General Away Temperature](#general-away-temperature)
  - [Temperature Priority](#temperature-priority)

## Configure Presence (or Absence)

If this feature is selected, it allows you to dynamically adjust the preset temperatures of the thermostat when presence (or absence) is detected. To do this, you need to configure the temperature to be used for each preset when presence is disabled. When the presence sensor turns off, these temperatures will be applied. When it turns back on, the "normal" temperature configured for the preset will be used. See [preset management](feature-presets.md).

To configure presence, fill out this form:

![image](images/config-presence.png)

For this, you simply need to configure an **occupancy sensor** whose state must be 'on' or 'home' if someone is present, or 'off' or 'not_home' otherwise.

Temperatures are configured in the entities of the device corresponding to your _VTherm_ (Settings/Integration/Versatile Thermostat/the vtherm).

## General Away Temperature

In addition to preset-specific away temperatures (eco_away, comfort_away, etc.), you can configure a **general away temperature** (`away_temp`) that serves as a fallback when absence is detected but no preset is active (manual mode).

This is particularly useful when:
- You want a consistent temperature during absence regardless of which preset was active
- You use manual temperature control but still want energy savings when away
- You want a simple "away" temperature without managing multiple preset-away temperatures

**Configuration:**
- The `away_temp` parameter can be configured during the presence configuration step
- It is optional - if not configured, the thermostat will maintain the current temperature when absent in manual mode
- The value can be adjusted after setup via a number entity: `number.<vtherm_name>_away_temp`

**Central Configuration:**
- If using central presence configuration, the `away_temp` is configured centrally and inherited by all thermostats
- Individual thermostats using central configuration will not have their own `away_temp` number entity

## Temperature Priority

When absence is detected, the thermostat applies temperatures in the following priority order:

1. **Preset-specific away temperature** (highest priority): If a preset is active (eco, comfort, boost), the corresponding preset-away temperature is used (e.g., `eco_away_temp`, `comfort_away_temp`)
2. **General away temperature**: If no preset is active (manual mode) and `away_temp` is configured, this temperature is used
3. **Current temperature** (lowest priority): If no preset is active and `away_temp` is not configured, the current target temperature is maintained

**Examples:**
- Thermostat in ECO preset + absence detected → uses `eco_away_temp` (16°C)
- Thermostat in manual mode (22°C) + absence detected + `away_temp` configured (15°C) → uses `away_temp` (15°C)
- Thermostat in manual mode (22°C) + absence detected + `away_temp` not configured → keeps current temperature (22°C)

This priority system ensures that preset-specific temperatures always take precedence, while the general away temperature provides a sensible default for manual mode.

WARNING: People groups do not work as a presence sensor. They are not recognized as a presence sensor. You need to use a template as described here [Using a People Group as a Presence Sensor](troubleshooting.md#using-a-people-group-as-a-presence-sensor).

> ![Tip](images/tips.png) _*Notes*_
>
> 1. The temperature change is immediate and is reflected on the front panel. The calculation will consider the new target temperature at the next cycle calculation.
> 2. You can use the direct person.xxxx sensor or a Home Assistant sensor group. The presence sensor handles the states `on` or `home` as present and `off` or `not_home` as absent.
> 3. To pre-heat your home when everyone is absent, you can add an `input_boolean` entity to your people group. If you set this `input_boolean` to 'On', the presence sensor will be forced to 'On' and the presets with presence will be used. You can also set this `input_boolean` to 'On' via an automation, for example, when you leave a zone to start preheating your home.