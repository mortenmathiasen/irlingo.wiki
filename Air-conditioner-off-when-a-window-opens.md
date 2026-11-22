# Air conditioner off when a window opens

**Goal:** don't heat or cool with the windows open. Switch the air conditioner off when a window has been open for a minute, and restore it when the window closes.

**You need:** the climate entity from [[Air conditioner thermostat in Home Assistant]] and a window or door sensor in Home Assistant (e.g. Zigbee).

## Step 1: Switch off and remember the state

The automation saves the current state in a scene, then switches off:

```yaml
automation:
  - alias: A/C off when window opens
    triggers:
      - trigger: state
        entity_id: binary_sensor.livingroom_window
        to: "on"
        for: "00:01:00"
    conditions:
      - condition: not
        conditions:
          - condition: state
            entity_id: climate.living_room_air_conditioner
            state: "off"
    actions:
      - action: scene.create
        data:
          scene_id: aircon_before_window
          snapshot_entities:
            - climate.living_room_air_conditioner
      - action: climate.set_hvac_mode
        target:
          entity_id: climate.living_room_air_conditioner
        data:
          hvac_mode: "off"
```

## Step 2: Restore when the window closes

```yaml
  - alias: A/C restore when window closes
    triggers:
      - trigger: state
        entity_id: binary_sensor.livingroom_window
        to: "off"
        for: "00:00:30"
    conditions:
      - condition: template
        value_template: "{{ states('scene.aircon_before_window') != 'unknown' }}"
    actions:
      - action: scene.turn_on
        target:
          entity_id: scene.aircon_before_window
```

Restoring the scene sends one IR code with the saved mode, temperature and fan speed.

## Variations

- **Several windows:** list them all under `entity_id` in the trigger, or use a group of window sensors.
- **Nobody home:** switch off with a `zone` or person trigger instead of a window sensor.
- **Notify instead:** send a phone notification "The window is open while heating" and let the user decide.
