# Manual Testing Plan for General Away Temperature Feature

This document provides comprehensive manual testing instructions for the new `away_temp` feature implemented in Versatile Thermostat.

## Table of Contents

- [Feature Overview](#feature-overview)
- [Prerequisites](#prerequisites)
- [Testing Environment Setup](#testing-environment-setup)
- [Test Scenarios](#test-scenarios)
  - [Test 1: Number Entity Creation (Non-Central Config)](#test-1-number-entity-creation-non-central-config)
  - [Test 2: Number Entity Creation (Central Config)](#test-2-number-entity-creation-central-config)
  - [Test 3: Temperature Priority - Preset Active](#test-3-temperature-priority---preset-active)
  - [Test 4: Temperature Priority - Manual Mode with away_temp](#test-4-temperature-priority---manual-mode-with-away_temp)
  - [Test 5: Temperature Priority - Manual Mode without away_temp](#test-5-temperature-priority---manual-mode-without-away_temp)
  - [Test 6: Number Entity Value Updates](#test-6-number-entity-value-updates)
  - [Test 7: Extra State Attributes](#test-7-extra-state-attributes)
  - [Test 8: Central Config Inheritance](#test-8-central-config-inheritance)
  - [Test 9: Presence/Absence Transitions](#test-9-presenceabsence-transitions)
  - [Test 10: Edge Cases](#test-10-edge-cases)
- [Verification Checklist](#verification-checklist)

---

## Feature Overview

The **general away temperature** (`away_temp`) is a new feature that provides a fallback temperature when absence is detected but no preset is active (manual mode). This complements the existing preset-specific away temperatures.

**Key Characteristics:**
- Optional parameter configured during presence setup
- Creates a number entity for UI adjustment: `number.<vtherm_name>_away_temp`
- Exposed in state attributes for debugging
- Respects central configuration settings
- Priority: preset-away → general away_temp → current temperature

---

## Prerequisites

**Required:**
- Home Assistant development environment (devcontainer or production instance)
- Versatile Thermostat integration installed with your changes
- Basic understanding of Home Assistant configuration

**Helpful:**
- Access to Developer Tools → States
- Access to Developer Tools → Services
- Logging level set to `debug` for `custom_components.versatile_thermostat`

---

## Testing Environment Setup

### Option 1: Using VSCode Devcontainer (Recommended)

1. **Start the devcontainer:**
   ```bash
   # Open VSCode Command Palette (Cmd/Ctrl + Shift + P)
   # Select: "Dev Containers: Reopen in Container"
   ```

2. **Launch Home Assistant:**
   ```bash
   # Open VSCode Command Palette
   # Select: "Tasks: Run Task"
   # Choose: "Run Home Assistant on port 9123"
   ```

3. **Access Home Assistant:**
   - Open browser: http://localhost:9123
   - Complete initial setup if first time

### Option 2: Production/Test Home Assistant

1. **Copy modified files to custom_components:**
   ```bash
   # Backup existing installation
   cp -r /config/custom_components/versatile_thermostat \
         /config/custom_components/versatile_thermostat.backup

   # Copy your modified files
   # (base_thermostat.py, number.py, etc.)
   ```

2. **Restart Home Assistant**

3. **Verify installation:**
   - Check logs for any errors
   - Configuration → Integrations → Versatile Thermostat

---

## Test Scenarios

### Test 1: Number Entity Creation (Non-Central Config)

**Objective:** Verify that the away_temp number entity is created for thermostats with presence feature enabled.

**Test Steps:**

1. **Create a new VTherm with presence feature:**
   - Go to Configuration → Integrations → Add Integration
   - Select "Versatile Thermostat"
   - Configure:
     - Name: "Test VTherm Away Temp"
     - Type: "Over Switch"
     - Heater: `input_boolean.fake_heater_switch1`
     - Temperature sensor: `input_number.fake_temperature_sensor1`
     - Enable presence feature: **Yes**
     - Presence sensor: `input_boolean.fake_presence_sensor1`
     - Use central presence config: **No**
     - Set `away_temp`: **15.0°C**

2. **Verify number entity creation:**
   - Go to Developer Tools → States
   - Search for: `number.test_vtherm_away_temp_away_temp`
   - **Expected:** Entity exists with state = 15.0

3. **Check entity attributes:**
   - Click on the entity
   - **Expected attributes:**
     - `unit_of_measurement`: °C
     - `min`: 7 (or your configured min_temp)
     - `max`: 35 (or your configured max_temp)
     - `step`: 0.1 (or your configured step)

**Expected Result:** ✅ PASS - Number entity created and configured correctly

---

### Test 2: Number Entity Creation (Central Config)

**Objective:** Verify that away_temp number entity is created for central configuration.

**Test Steps:**

1. **Create central configuration (if not exists):**
   - Go to Configuration → Integrations → Add Integration
   - Select "Versatile Thermostat"
   - Type: "Central Configuration"
   - Enable presence feature: **Yes**
   - Set `away_temp`: **14.0°C**

2. **Verify number entity creation:**
   - Go to Developer Tools → States
   - Search for: `number.central_configuration_away_temp`
   - **Expected:** Entity exists with state = 14.0

3. **Create a VTherm using central config:**
   - Create new VTherm
   - Use presence central config: **Yes**
   - **Expected:** No individual `away_temp` number entity created

**Expected Result:** ✅ PASS - Central config entity created, individual VTherm does not duplicate entity

---

### Test 3: Temperature Priority - Preset Active

**Objective:** Verify that preset-specific away temperatures take priority over general away_temp.

**Test Steps:**

1. **Setup:**
   - Use VTherm from Test 1
   - Configure preset temperatures:
     - ECO: 18.0°C
     - ECO_AWAY: 16.0°C
   - Ensure `away_temp` = 15.0°C

2. **Test sequence:**
   - Set thermostat to ECO preset
   - Check current target: **Expected: 18.0°C**
   - Turn OFF presence sensor: `input_boolean.fake_presence_sensor1`
   - Check current target: **Expected: 16.0°C** (ECO_AWAY, NOT 15.0°C)

3. **Check logs:**
   ```
   # Should see:
   "presence will set new target temperature: 16.00"
   "Temperature reason: MSG_TARGET_TEMP_ABSENCE_DETECTED"
   ```

**Expected Result:** ✅ PASS - Preset-specific away temperature (16.0°C) used instead of general away_temp (15.0°C)

---

### Test 4: Temperature Priority - Manual Mode with away_temp

**Objective:** Verify that general away_temp is used when no preset is active.

**Test Steps:**

1. **Setup:**
   - Use VTherm from Test 1
   - `away_temp` configured as 15.0°C

2. **Test sequence:**
   - Set thermostat to manual mode (no preset)
   - Set target temperature to 22.0°C
   - Turn ON presence sensor
   - Check current target: **Expected: 22.0°C**
   - Turn OFF presence sensor
   - Check current target: **Expected: 15.0°C** (away_temp)

3. **Check logs:**
   ```
   # Should see:
   "presence will set new target temperature: 15.00"
   "Temperature reason: MSG_TARGET_TEMP_ABSENCE_DETECTED"
   ```

**Expected Result:** ✅ PASS - General away_temp (15.0°C) used when no preset active

---

### Test 5: Temperature Priority - Manual Mode without away_temp

**Objective:** Verify that current temperature is maintained when away_temp is not configured.

**Test Steps:**

1. **Create new VTherm without away_temp:**
   - Same config as Test 1
   - But leave `away_temp` **empty/unconfigured**

2. **Test sequence:**
   - Set thermostat to manual mode (no preset)
   - Set target temperature to 22.0°C
   - Turn ON presence sensor
   - Check current target: **Expected: 22.0°C**
   - Turn OFF presence sensor
   - Check current target: **Expected: 22.0°C** (unchanged)

3. **Verify no temperature reason set:**
   - Check logs
   - **Expected:** No "MSG_TARGET_TEMP_ABSENCE_DETECTED" message

**Expected Result:** ✅ PASS - Current temperature maintained when away_temp not configured

---

### Test 6: Number Entity Value Updates

**Objective:** Verify that updating the number entity updates the VTherm away_temp value.

**Test Steps:**

1. **Update via UI:**
   - Go to Developer Tools → States
   - Find: `number.test_vtherm_away_temp_away_temp`
   - Set value to: **13.5°C**

2. **Trigger absence:**
   - Set VTherm to manual mode
   - Turn OFF presence sensor
   - Check target temperature: **Expected: 13.5°C**

3. **Update via service call:**
   ```yaml
   service: number.set_value
   target:
     entity_id: number.test_vtherm_away_temp_away_temp
   data:
     value: 12.0
   ```
   - Trigger absence again
   - Check target temperature: **Expected: 12.0°C**

**Expected Result:** ✅ PASS - Number entity updates reflect in thermostat behavior

---

### Test 7: Extra State Attributes

**Objective:** Verify that away_temp is exposed in climate entity state attributes.

**Test Steps:**

1. **Check state attributes:**
   - Go to Developer Tools → States
   - Find: `climate.test_vtherm_away_temp`
   - Expand attributes
   - Look for `preset_temperatures` attribute

2. **Verify away_temp is present:**
   ```yaml
   preset_temperatures:
     frost_temp: 7.0
     eco_temp: 18.0
     comfort_temp: 21.0
     boost_temp: 23.0
     frost_away_temp: 7.0
     eco_away_temp: 16.0
     comfort_away_temp: 19.0
     boost_away_temp: 21.0
     away_temp: 15.0  # <-- Should be present
   ```

**Expected Result:** ✅ PASS - away_temp visible in state attributes

---

### Test 8: Central Config Inheritance

**Objective:** Verify that VTherms using central presence config inherit away_temp value.

**Test Steps:**

1. **Setup central config:**
   - Central configuration `away_temp` = 14.0°C

2. **Create VTherm using central config:**
   - Create new VTherm
   - Use presence central config: **Yes**
   - Check that no local away_temp number entity exists

3. **Test behavior:**
   - Set VTherm to manual mode
   - Turn OFF presence
   - Check target temperature: **Expected: 14.0°C** (from central config)

4. **Update central config:**
   - Change central `away_temp` to 13.0°C
   - Trigger absence on VTherm again
   - Check target temperature: **Expected: 13.0°C** (updated value)

**Expected Result:** ✅ PASS - Central config away_temp properly inherited and updated

---

### Test 9: Presence/Absence Transitions

**Objective:** Verify smooth transitions between present and absent states.

**Test Steps:**

1. **Test rapid transitions:**
   - VTherm in manual mode at 22.0°C
   - `away_temp` configured as 15.0°C
   - Presence ON → temp should be 22.0°C
   - Presence OFF → temp should be 15.0°C
   - Presence ON → temp should be 22.0°C
   - Presence OFF → temp should be 15.0°C
   - Repeat 5 times

2. **Verify state consistency:**
   - No temperature flickering
   - Logs show correct temperature reasons
   - State attributes update correctly

**Expected Result:** ✅ PASS - Smooth transitions without issues

---

### Test 10: Edge Cases

**Objective:** Test boundary conditions and edge cases.

**Test Cases:**

#### Test 10.1: away_temp = 0
- Configure `away_temp` = 0.0°C
- Turn OFF presence
- **Expected:** Temperature set to 0.0°C (away_temp is considered configured)

#### Test 10.2: away_temp = min_temp
- Configure `away_temp` = 7.0°C (min_temp)
- Turn OFF presence
- **Expected:** Temperature set to 7.0°C

#### Test 10.3: away_temp = max_temp
- Configure `away_temp` = 35.0°C (max_temp)
- Turn OFF presence in AC mode
- **Expected:** Temperature set to 35.0°C

#### Test 10.4: Preset change while absent
- Absence detected with ECO preset (eco_away_temp = 16.0°C)
- Change to COMFORT preset
- **Expected:** Temperature changes to comfort_away_temp (19.0°C)

#### Test 10.5: Window detection overrides away_temp
- Absence detected → away_temp applied
- Window opened
- **Expected:** Window action temperature takes precedence

**Expected Result:** ✅ PASS - All edge cases handled correctly

---

## Verification Checklist

Use this checklist to verify complete implementation:

### Code Implementation
- [x] `away_temp` constant defined in const.py
- [x] Configuration schema includes `away_temp`
- [x] Storage in BaseThermostat (`_away_temp`)
- [x] Properties `away_temp` and `is_away_temp_configured`
- [x] Application logic in state_manager.py
- [x] Extra state attributes exposure
- [x] Number entity creation (non-central)
- [x] Number entity creation (central config)
- [x] Central config support and cleaning

### Tests
- [x] State manager unit tests
- [x] Number entity creation tests
- [x] Temperature priority tests
- [x] Central config tests
- [x] Edge case tests

### Documentation
- [x] English documentation updated
- [x] French documentation updated
- [x] German documentation updated
- [x] Manual testing plan created

### Manual Testing
- [ ] Test 1: Number entity creation (non-central) - PASS/FAIL
- [ ] Test 2: Number entity creation (central) - PASS/FAIL
- [ ] Test 3: Temperature priority (preset active) - PASS/FAIL
- [ ] Test 4: Temperature priority (manual with away_temp) - PASS/FAIL
- [ ] Test 5: Temperature priority (manual without away_temp) - PASS/FAIL
- [ ] Test 6: Number entity value updates - PASS/FAIL
- [ ] Test 7: Extra state attributes - PASS/FAIL
- [ ] Test 8: Central config inheritance - PASS/FAIL
- [ ] Test 9: Presence/absence transitions - PASS/FAIL
- [ ] Test 10: Edge cases - PASS/FAIL

### Code Quality
- [x] Code formatted with black
- [ ] No linting errors
- [ ] No type errors
- [ ] Git commit with descriptive message

---

## Test Results Template

Use this template to record your test results:

```markdown
## Test Results - [Date]

**Tester:** [Your Name]
**Environment:** [Devcontainer / Production / Test HA]
**HA Version:** [Version Number]
**VTherm Version:** [Version/Commit Hash]

### Test Summary

| Test | Result | Notes |
|------|--------|-------|
| Test 1: Number Entity (Non-Central) | ✅ PASS / ❌ FAIL | |
| Test 2: Number Entity (Central) | ✅ PASS / ❌ FAIL | |
| Test 3: Priority - Preset Active | ✅ PASS / ❌ FAIL | |
| Test 4: Priority - Manual w/ away_temp | ✅ PASS / ❌ FAIL | |
| Test 5: Priority - Manual w/o away_temp | ✅ PASS / ❌ FAIL | |
| Test 6: Number Entity Updates | ✅ PASS / ❌ FAIL | |
| Test 7: State Attributes | ✅ PASS / ❌ FAIL | |
| Test 8: Central Config | ✅ PASS / ❌ FAIL | |
| Test 9: Transitions | ✅ PASS / ❌ FAIL | |
| Test 10: Edge Cases | ✅ PASS / ❌ FAIL | |

### Issues Found

1. [Issue description]
   - **Severity:** Critical / Major / Minor
   - **Steps to reproduce:**
   - **Expected behavior:**
   - **Actual behavior:**

### Screenshots

[Attach relevant screenshots]

### Logs

[Attach relevant log excerpts]

### Conclusion

- Overall Status: ✅ READY FOR PR / ⚠️ ISSUES FOUND / ❌ NOT READY
- Recommendation: [Your recommendation]
```

---

## Tips for Effective Testing

1. **Enable debug logging:**
   ```yaml
   logger:
     default: warning
     logs:
       custom_components.versatile_thermostat: debug
   ```

2. **Use Developer Tools:**
   - States: Monitor real-time entity states
   - Services: Trigger actions manually
   - Logs: View detailed logs

3. **Test systematically:**
   - Complete one test scenario fully before moving to next
   - Document all deviations from expected behavior
   - Take screenshots of important states

4. **Verify logs:**
   - Look for temperature reason messages
   - Check for any errors or warnings
   - Verify correct temperature calculations

5. **Test with real sensors when possible:**
   - Use actual presence sensors if available
   - Test with real heating devices (safely)
   - Monitor actual temperature changes

---

## Support and Troubleshooting

**Common Issues:**

1. **Number entity not appearing:**
   - Verify presence feature is enabled
   - Check that central config setting matches expectation
   - Restart Home Assistant

2. **away_temp not applied:**
   - Verify absence is detected (check presence sensor state)
   - Ensure VTherm is in manual mode (no preset active)
   - Check logs for temperature calculation messages

3. **Wrong temperature priority:**
   - Verify preset configuration
   - Check all away temperature values
   - Review state_manager.py logic

**Getting Help:**

- Check logs: Configuration → Logs
- Review state attributes: Developer Tools → States
- Test with minimal configuration first
- Compare with working VTherms

---

## Conclusion

This manual testing plan provides comprehensive coverage of the away_temp feature. Complete all test scenarios before submitting your pull request to ensure the implementation is robust and bug-free.

**Good luck with your testing!** 🧪
