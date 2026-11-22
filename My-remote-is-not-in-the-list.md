# My remote is not in the list

irlingo has 3,000+ remotes, but yours may be missing. This page shows how to find a close match or make a remote yourself.

## Step 1: Search more widely

- Search [conf/remotes](https://github.com/mortenmathiasen/irlingo/tree/master/conf/remotes) for the model number of the **remote** (on its back or in the battery compartment), not only the device.
- Manufacturers reuse codes: a remote for another model of the same brand often works. Try a few and test `KEY_POWER`.
- On a Pi: `irlingo-remotes available <brand>` lists every remote in the archive.

## Step 2: You have a LIRC file

If you find a `lircd.conf` for your remote (e.g. in the [LIRC database](https://sourceforge.net/p/lirc-remotes/code/ci/master/tree/remotes) or a forum), convert it:

```
tools/lirc2irlingo.py convert -o conf/remotes my-remote.lircd.conf
```

The result has one feature, `key`, with a value per button. It sends exactly what LIRC's `irsend` sends.

## Step 3: Record your remote (air conditioners and others)

[tools/ir2irlingo.py](https://github.com/mortenmathiasen/irlingo/blob/master/tools/ir2irlingo.py) builds a remote from recorded codes. It is made for air conditioners, which send all settings in every code.

1. **Record** with an IR receiver, e.g. on a Pi with the `gpio-ir` overlay and `ir-ctl --receive`.
2. **Write** one code per line in a JSON Lines file, with the settings it was sent for:
   ```
   {"features": {"mode": "HEAT", "temperature": "21", "fan": "AUTO"}, "durations": [3500, 1750, 435, 435, ...]}
   ```
   Include a base code, one code per value of each setting, and a few hundred random combinations.
3. **Derive** the remote:
   ```
   tools/ir2irlingo.py captures.jsonl -o conf/remotes/mybrand/aircon.json --description "My air conditioner"
   ```
   It reports any captures it cannot reproduce. Record more combinations and run it again.

Details: [Deriving a remote from recorded codes](https://github.com/mortenmathiasen/irlingo/blob/master/doc/remotes.md#deriving-a-remote-from-recorded-codes).

## Step 4: Air conditioners known by arduino-heatpumpir

The [arduino-heatpumpir](https://github.com/ToniA/arduino-heatpumpir) library knows 46 air conditioner and heat pump models (Daikin, Mitsubishi, Fujitsu, Gree, Toshiba and more). irlingo can turn them into remotes without recording anything. See [Air conditioners supported by arduino-heatpumpir](https://github.com/mortenmathiasen/irlingo/blob/master/doc/remotes.md#air-conditioners-supported-by-arduino-heatpumpir).

## Step 5: Use your own remote file

- **ESPHome:** put the JSON next to your YAML and use `file:` instead of `remote:`:
  ```yaml
  irlingo:
    - id: aircon
      file: my-remotes/aircon.json
  ```
- **Raspberry Pi:** give the path: `irlingo --remote ./aircon.json --feature mode=HEAT`.

## Step 6: Share it

If your remote works, please [open an issue or a pull request](https://github.com/mortenmathiasen/irlingo/issues) so others can use it too.
