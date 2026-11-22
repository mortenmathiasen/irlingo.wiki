# Pre-heat the summer house

**Goal:** turn on the heat in a summer house or cabin before you arrive, either on a schedule or from your phone.

Two ways: with Home Assistant and an ESP32, or with a Raspberry Pi and cron.

## Option A: Home Assistant + ESP32

**You need:** the climate entity from [[Air conditioner thermostat in Home Assistant]], and remote access to Home Assistant (e.g. the companion app with Home Assistant Cloud or a VPN).

### Step 1: From your phone

Open the thermostat card in the Home Assistant app on Friday afternoon, set **Heat** and 21 °C. Done.

### Step 2: Automatically, from a calendar

Create a calendar entry called "Summer house" (e.g. a local calendar or Google Calendar in Home Assistant). Then heat the house 3 hours before it starts:

```yaml
automation:
  - alias: Pre-heat the summer house
    triggers:
      - trigger: calendar
        event: start
        entity_id: calendar.family
        offset: "-3:00:00"
    conditions:
      - condition: template
        value_template: "{{ 'Summer house' in trigger.calendar_event.summary }}"
    actions:
      - action: climate.set_temperature
        target:
          entity_id: climate.living_room_air_conditioner
        data:
          hvac_mode: heat
          temperature: 21
```

### Step 3: Keep it frost-free when you leave

```yaml
  - alias: Summer house frost protection
    triggers:
      - trigger: calendar
        event: end
        entity_id: calendar.family
    conditions:
      - condition: template
        value_template: "{{ 'Summer house' in trigger.calendar_event.summary }}"
    actions:
      - action: climate.set_temperature
        target:
          entity_id: climate.living_room_air_conditioner
        data:
          hvac_mode: heat
          temperature: 10
```

`climate.living_room_air_conditioner` and `calendar.family` are examples. Find your entity IDs under **Settings → Devices & services → Entities**.

## Option B: Raspberry Pi + cron

**You need:** irlingo installed on a Pi as in [[Getting started with Raspberry Pi]].

### Step 1: Try the command

```
irlingo -r hvac_panasonic -f mode=HEAT -f temperature=21 -f option=AUTO -f fan=AUTO -f updown=AUTO -f leftright=AUTO
```

An air conditioner code carries every setting, so always give all of them.

### Step 2: Schedule it

`crontab -e`, then heat every Friday at 14:00 and go back to frost protection on Sunday at 18:00:

```
0 14 * * 5  /usr/bin/irlingo -r hvac_panasonic -f mode=HEAT -f temperature=21 -f option=AUTO -f fan=AUTO -f updown=AUTO -f leftright=AUTO >> /var/log/irlingo.log 2>&1
0 18 * * 0  /usr/bin/irlingo -r hvac_panasonic -f mode=HEAT -f temperature=10 -f option=AUTO -f fan=AUTO -f updown=AUTO -f leftright=AUTO >> /var/log/irlingo.log 2>&1
```

Use the full path `/usr/bin/irlingo`, because cron has a short `PATH`.

### Step 3: Trigger it from anywhere

With SSH access to the Pi (e.g. through a VPN):

```
ssh pi@summerhouse-pi irlingo -r hvac_panasonic -f mode=HEAT -f temperature=21
```

See [[Scripts cron and SSH on a Raspberry Pi]] for more.
