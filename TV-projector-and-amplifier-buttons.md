# TV, projector and amplifier buttons

**Goal:** buttons in Home Assistant for the keys of your TV, projector, amplifier or set-top box, for dashboards, scripts and voice assistants.

**You need:** an ESP32 with an IR LED, set up as in [[Getting started with ESP32 and ESPHome]].

## Step 1: Find your remotes and their keys

Look for each device in [conf/remotes](https://github.com/mortenmathiasen/irlingo/tree/master/conf/remotes) and open its JSON file. The keys are under `"features" → "key"`, e.g. for `sony/RM-ED011`:

```
KEY_POWER, KEY_MUTE, KEY_VOLUMEUP, KEY_VOLUMEDOWN, KEY_CHANNELUP, KEY_CHANNELDOWN, KEY_1 ... KEY_0, KEY_UP, KEY_DOWN, KEY_OK, KEY_HOME
```

Names are case sensitive: write them exactly as in the file.

The original remote's model number is usually printed on its back or in the battery compartment. If there are several candidates, try them one by one.

## Step 2: Add the remotes

```yaml
irlingo:
  - id: tv
    remote: sony/RM-ED011
  - id: projector
    remote: epson/ELPST12
  - id: amp
    remote: RC4330_01H_Philips_RC433001H_AMP   # file name only, when unique
```

## Step 3: Add a button per key

```yaml
button:
  - platform: irlingo
    remote_id: tv
    name: TV power
    features: {key: KEY_POWER}
  - platform: irlingo
    remote_id: tv
    name: TV volume up
    features: {key: KEY_VOLUMEUP}
  - platform: irlingo
    remote_id: tv
    name: TV volume down
    features: {key: KEY_VOLUMEDOWN}
  - platform: irlingo
    remote_id: tv
    name: TV mute
    features: {key: KEY_MUTE}

  - platform: irlingo
    remote_id: projector
    name: Projector power
    features: {key: KEY_POWER}
    repeat:              # some devices only react when a code is repeated
      times: 3
      wait_time: 25ms

  - platform: irlingo
    remote_id: amp
    name: Amplifier power
    features: {key: Power}
```

Feature names and values are checked when compiling, so a typo fails with a message listing the valid values.

## Step 4: A physical button on the ESP32

The board's BOOT button (GPIO0) can send a key too, e.g. as a bedside "TV off" button:

```yaml
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO0
      inverted: true
      mode: INPUT_PULLUP
      ignore_strapping_warning: true
    name: Boot button
    on_press:
      - irlingo.send:
          remote_id: tv
          features:
            key: KEY_POWER
```

## Step 5: Put them on a dashboard

Install the firmware, then add a **Button** or **Grid** card with the new `button.*` entities. Voice assistants can press them too, e.g. "press TV power".

## Tips

- Sony devices ignore a code sent once. irlingo's converted Sony remotes already send every code 3 times at 40 kHz.
- Leave 300–500 ms between codes when you send several in a row.
- Place the ESP32 where it sees all devices, or use two LEDs in series pointing in different directions (see [hardware](https://github.com/mortenmathiasen/irlingo/blob/master/doc/hardware.md)).

Next: combine the buttons into a [[Movie night scene]].
