# Getting started with ESP32 and ESPHome

This guide takes you from parts on the table to an IR remote in Home Assistant. It takes about an hour the first time.

## Step 1: Get the parts

| Part | Example | Approx. price |
|------|---------|---------------|
| ESP32 dev board (classic ESP32), see *Which chip?* below | ESP32-DevKitC, "ESP32 WROOM-32" boards | €4–8 |
| IR LED, 940 nm | Vishay TSAL6200 (wide beam) or TSAL6100 (narrow, longer range) | €0.30–0.70 |
| NPN transistor | BC337-40 or 2N2222A | €0.10–0.40 |
| Resistors | 33 Ω (LED) and 1 kΩ (transistor base) | €0.10–0.30 |
| USB cable and charger | most people already have one | – |

Total: roughly **€7–10**, depending on where you buy.

### Which chip?

irlingo uses ESPHome's `remote_transmitter`, so it builds for several chips. The classic ESP32 is the safe choice; the others compile in irlingo's CI but have not been tested on hardware yet (since irlingo 3.3.0).

| Chip | Example board | Status | Transmitter pin | RAM used by the test build |
|------|---------------|--------|-----------------|----------------------------|
| ESP32 | ESP32-DevKitC | tested | `GPIO4` | 13% |
| ESP32-S3 | ESP32-S3-DevKitC-1 | compiles | `GPIO4` | 16% |
| ESP32-C3 | ESP32-C3-DevKitM-1 | compiles | `GPIO4` | 17% |
| ESP32-C6 | ESP32-C6-DevKitC-1 | compiles | `GPIO18` | 13% |
| RP2040 | Raspberry Pi Pico W | compiles | `GPIO4` | 29% |
| ESP8266 | Wemos D1 mini | compiles; little memory | `GPIO4` (`D2`) | 57% |

Each remote also takes about 1.4 times its file size in RAM when the device starts, e.g. 16 KB for `hvac_panasonic`. The ESP32 family has room for many remotes; the ESP8266 only for one small remote, so prefer an ESP32. Pins to avoid and the 5 V pin of each chip: [ESP32 and other ESPHome chips](https://github.com/mortenmathiasen/irlingo/blob/master/doc/hardware.md#esp32-and-other-esphome-chips). The chip settings for the YAML: [Supported chips](https://github.com/mortenmathiasen/irlingo/blob/master/doc/esphome.md#supported-chips).

Using another chip than the classic ESP32? Replace the `esp32:` block in step 4 with your chip's, and use its transmitter pin.

## Step 2: Build the IR LED circuit

```
5V ───[ 33 Ω ]───►|───┐
                 LED  │ collector
GPIO4 ──[ 1 kΩ ]────── B   NPN (BC337, 2N2222)
                      │ emitter
GND ──────────────────┘
```

- The LED's long leg (anode) goes to the 33 Ω resistor.
- Take 5 V from the board's `5V` or `VIN` pin. It carries the USB supply.
- The LED then gets about 100 mA, which gives several metres of range.

See [Connecting an IR LED](https://github.com/mortenmathiasen/irlingo/blob/master/doc/hardware.md) for details, other pins and a two-LED variant.

## Step 3: Find your remote

Look for your device in [conf/remotes](https://github.com/mortenmathiasen/irlingo/tree/master/conf/remotes), one folder per manufacturer. On GitHub you can press `t` and type a model name.

- Air conditioners and heat pumps: 47 remotes named `hvac_*`, e.g. `panasonic/hvac_panasonic`, `daikin/hvac_daikin`, `mitsubishi/hvac_mitsubishi_fd`. See [[Supported air conditioners]].
- TVs, amplifiers, projectors and so on, converted from the LIRC database: e.g. `sony/RM-ED011`, `epson/ELPST12`.

Open the JSON file and look at `"features"` to see the key names and settings, e.g. `KEY_POWER`, `KEY_VOLUMEUP`, or `mode`, `temperature` and `fan` for an air conditioner.

Not there? See [[My remote is not in the list]].

## Step 4: Write the ESPHome configuration

You need ESPHome 2026.11 or newer, e.g. the ESPHome add-on in Home Assistant. Create a new device and replace its YAML with something like this:

```yaml
esphome:
  name: ir-livingroom

esp32:
  board: esp32dev
  framework:
    type: esp-idf

logger:
api:
ota:
  - platform: esphome

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

external_components:
  - source: github://mortenmathiasen/irlingo@v3.3.0
    components: [irlingo]

remote_transmitter:
  id: ir_tx
  pin: GPIO4
  carrier_duty_percent: 50%
  non_blocking: true

irlingo:
  - id: tv
    remote: sony/RM-ED011

button:
  - platform: irlingo
    remote_id: tv
    name: TV power
    features:
      key: KEY_POWER
```

- `irlingo:` lists the remotes you use. Each gets an `id`.
- `button:` creates a button entity in Home Assistant that sends one key.
- The version after `@` pins irlingo and its remotes. Change it to upgrade.

## Step 5: Flash the board

The first time, connect the ESP32 by USB and install from the ESPHome dashboard, or from the command line:

```
esphome run ir-livingroom.yaml --device /dev/ttyUSB0
```

After that, updates go over Wi-Fi.

## Step 6: Add it to Home Assistant

Home Assistant discovers the device (**Settings → Devices & services → ESPHome**). Add it, and the `TV power` button appears.

## Step 7: Test

1. Point the LED at the TV and press the button in Home Assistant.
2. Nothing happens? Look at the LED through a phone camera while pressing. Most cameras show IR as a faint purple flash.
3. Check the ESPHome log for `Sent ...` lines.
4. Still nothing: see [Testing with a visible LED](https://github.com/mortenmathiasen/irlingo/blob/master/doc/hardware.md#testing-with-a-visible-led) and [the ESPHome troubleshooting section](https://github.com/mortenmathiasen/irlingo/blob/master/doc/esphome.md#troubleshooting).

## Next

- [[Air conditioner thermostat in Home Assistant]]
- [[TV projector and amplifier buttons]]
- Full reference: [irlingo on ESPHome](https://github.com/mortenmathiasen/irlingo/blob/master/doc/esphome.md)
