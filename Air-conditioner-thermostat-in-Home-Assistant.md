# Air conditioner thermostat in Home Assistant

**Goal:** control an air conditioner or air-to-air heat pump from Home Assistant as a normal thermostat (mode, target temperature, fan speed), from the dashboard, the app, voice assistants and automations.

**You need:** an ESP32 with an IR LED, set up as in [[Getting started with ESP32 and ESPHome]].

This is what irlingo was originally built for: a Panasonic air conditioner in a summer house.

## Step 1: Find the remote

irlingo has 47 air conditioner and heat pump remotes, for Daikin, Mitsubishi Electric, Mitsubishi Heavy, Fujitsu, Gree, Panasonic, Samsung, Toshiba, Hitachi, Midea, Hisense, Sharp, Nibe, Carrier and more. Find yours in [[Supported air conditioners]].

| Example | irlingo remote |
|---------|----------------|
| Panasonic (e.g. JKE models) | `panasonic/hvac_panasonic` |
| Daikin with remote ARC452A1 | `daikin/hvac_daikin` |
| Mitsubishi Electric MSZ FD / FH series | `mitsubishi/hvac_mitsubishi_fd` |
| Fujitsu Nocria (remote AR-PZ2) | `fujitsu/hvac_fujitsu_awyz` |
| Nibe air-to-air heat pump | `nibe/hvac_nibe` |
| Not in the list | derive a remote, see [[My remote is not in the list]] |

The remotes besides Panasonic, Nibe and Carrier NQV were added after irlingo 3.2.1. Until the next release, use `github://mortenmathiasen/irlingo@master` as the `source` in `external_components`.

## Step 2: Add the remote and a climate entity

Add this to the device's ESPHome YAML, next to `remote_transmitter:`:

```yaml
irlingo:
  - id: aircon
    remote: panasonic/hvac_panasonic

climate:
  - platform: irlingo
    remote_id: aircon
    name: Living room air conditioner
    fixed: {option: AUTO, updown: AUTO, leftright: AUTO}
```

- The modes, temperatures and fan speeds are read from the remote: `HEAT` becomes heat, `COOL` cool, `AUTO` heat/cool, `FAN` fan only, `OFF` off.
- `fixed` holds settings sent with every code, here the vanes and the "option" setting.
- Don't use `/` in names (e.g. "A/C"), because ESPHome rejects it.

## Step 3: Show the room temperature (optional)

If the ESP32 or Home Assistant has a temperature sensor in the room, the thermostat card can show it:

```yaml
sensor:
  - platform: homeassistant
    id: livingroom_temperature
    entity_id: sensor.livingroom_temperature

climate:
  - platform: irlingo
    remote_id: aircon
    name: Living room air conditioner
    fixed: {option: AUTO, updown: AUTO, leftright: AUTO}
    sensor: livingroom_temperature
```

## Step 4: Remotes with a power feature

All remotes except `hvac_panasonic` switch on and off with a separate `power` feature. The climate entity handles that by itself: `off` sends `power: OFF`, and the other modes send `power: ON`. So a Daikin needs no more than this:

```yaml
irlingo:
  - id: aircon
    remote: daikin/hvac_daikin

climate:
  - platform: irlingo
    remote_id: aircon
    name: Living room air conditioner
    fixed: {vertical: AUTO, horizontal: AUTO}
```

To offer only some modes, or send other settings with a mode, map them explicitly:

```yaml
irlingo:
  - id: heatpump
    remote: nibe/hvac_nibe

climate:
  - platform: irlingo
    remote_id: heatpump
    name: Heat pump
    modes:
      heat: {mode: HEAT, power: ON}
      cool: {mode: COOL, power: ON}
      fan_only: {mode: FAN, power: ON}
      off: {power: OFF}
    fixed: {vertical: AUTO, horizontal: AUTO}
```

## Step 5: Install and use

1. Install the new firmware from the ESPHome dashboard.
2. Add a **Thermostat** card for the new climate entity to a dashboard.
3. Change the mode or temperature. Each change sends one IR code with the complete state.

## Good to know

- IR is one way: the air conditioner does not report back, so Home Assistant shows what was sent last. If someone uses the original remote, Home Assistant does not know.
- After the ESP32 restarts, the entity shows its last state again without sending it, so a restart does not switch the air conditioner.
- Point the LED at the indoor unit with a clear line of sight. A narrow-beam LED (TSAL6100) gives more range.

## Ideas for automations

- [[Pre-heat the summer house]] before you arrive
- [[Air conditioner off when a window opens]]
- Cool the bedroom at 22:00 in summer, and switch off at 07:00
