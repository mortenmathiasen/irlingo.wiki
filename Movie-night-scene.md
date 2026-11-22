# Movie night scene

**Goal:** one tap (or "Hey, movie night") switches on the projector and the amplifier, dims the lights and sets the air conditioner to quiet.

**You need:** the buttons from [[TV projector and amplifier buttons]] and, optionally, the climate entity from [[Air conditioner thermostat in Home Assistant]].

## Step 1: Check the entity IDs

Under **Settings → Devices & services → Entities**, find the IDs of your buttons, e.g. `button.ir_livingroom_projector_power`. The examples below use short names. Replace them with yours.

## Step 2: Create a script

**Settings → Automations & scenes → Scripts → Add script → Edit in YAML**:

```yaml
alias: Movie night
icon: mdi:movie-open
sequence:
  - action: button.press
    target:
      entity_id: button.projector_power
  - delay: "00:00:01"                 # give each device time between codes
  - action: button.press
    target:
      entity_id: button.amplifier_power
  - delay: "00:00:01"
  - action: light.turn_on
    target:
      area_id: living_room
    data:
      brightness_pct: 10
  - action: climate.set_fan_mode
    target:
      entity_id: climate.living_room_air_conditioner
    data:
      fan_mode: VERYSLOW
```

- Keep the delays: IR codes sent at the same moment disturb each other.
- The fan modes are named as in the remote, e.g. `AUTO`, `VERYSLOW`, `SLOW` for `hvac_panasonic`.

## Step 3: The matching "Movie off" script

```yaml
alias: Movie off
icon: mdi:movie-off
sequence:
  - action: button.press
    target:
      entity_id: button.projector_power
  - delay: "00:00:01"
  - action: button.press
    target:
      entity_id: button.amplifier_power
  - action: light.turn_on
    target:
      area_id: living_room
    data:
      brightness_pct: 80
```

Many projectors want a second power press to confirm switching off. In that case, add another `button.press` after a 2-second delay.

## Step 4: Start it

- Add the script to a dashboard as a button.
- Expose it to Assist, Google or Alexa to start it by voice.
- Trigger it from an NFC tag on the coffee table.

## Note about power toggles

Most IR remotes have a single power key that toggles. irlingo cannot know whether the device is on, so a script can switch a device off if it was already on. If your remote has separate `KEY_POWERON`/`KEY_POWEROFF` keys (look in its JSON file), use those instead.
