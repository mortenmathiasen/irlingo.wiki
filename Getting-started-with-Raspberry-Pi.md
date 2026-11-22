# Getting started with Raspberry Pi

On a Raspberry Pi, irlingo is a command: `irlingo --remote ... --feature ...`. Anything that can run a command can send IR, including scripts, cron, Home Assistant, Node-RED or SSH.

## Step 1: Connect an IR LED

Use a ready-made board, e.g. the [ANAVI Infrared pHAT](https://anavi.technology/) (transmitter on GPIO 17), or build the transistor circuit:

```
5V (pin 2) ───[ 33 Ω ]───►|───┐
                         LED  │ collector
GPIO17 (pin 11) ──[ 1 kΩ ]─── B   NPN (BC337, 2N2222)
                              │ emitter
GND (pin 6) ──────────────────┘
```

Parts and alternatives: [Connecting an IR LED](https://github.com/mortenmathiasen/irlingo/blob/master/doc/hardware.md).

## Step 2: Enable the kernel IR transmitter

Add this line to `/boot/firmware/config.txt` (`/boot/config.txt` before Bookworm) and reboot:

```
dtoverlay=gpio-ir-tx,gpio_pin=17
```

Check that the transmitter is there:

```
$ ls -l /dev/lirc0
crw-rw---- 1 root video 251, 0 Nov 21 10:00 /dev/lirc0
```

To send without `sudo`, add yourself to the device's group and log in again:

```
sudo usermod -aG video $USER
```

## Step 3: Install irlingo

> **New in 3.3.0:** the package now includes 47 air conditioner remotes (44 new, for Daikin, Mitsubishi, Fujitsu, Gree, Samsung, Toshiba and more). Upgrading from an older version: install the new package over the old one; nothing needs to be configured again.

Download the package for your Pi from the [releases](https://github.com/mortenmathiasen/irlingo/releases). Run `dpkg --print-architecture`: `arm64` needs `aarch64`, and `armhf` needs `armv6` (works on every Pi) or `armv7`.

```
sudo apt install ./irlingo_3.3.0_aarch64.deb
```

## Step 4: Add the remotes you need

The package contains irlingo's 47 air conditioner and heat pump remotes, e.g. `panasonic/hvac_panasonic`, `daikin/hvac_daikin`, `mitsubishi/hvac_mitsubishi_fd` (see [[Supported air conditioners]]). Add others from the archive of 3,000+ remotes:

```
irlingo-remotes available samsung        # search
sudo irlingo-remotes add sony            # every Sony remote
sudo irlingo-remotes add epson/ELPST12   # one remote
```

## Step 5: Find the keys or settings of a remote

```
irlingo --list | grep -i sony
irlingo --remote sony/RM-ED011 --help
```

`--help` after a remote lists its features and values, e.g. `key: KEY_POWER, KEY_VOLUMEUP, ...`, or `mode`, `temperature`, `fan` for an air conditioner.

## Step 6: Send

```
irlingo --remote sony/RM-ED011 --feature key=KEY_POWER
irlingo --remote hvac_panasonic --feature mode=HEAT --feature temperature=21
```

- A successful send prints nothing and exits with status 0.
- Add `--verbose=INFO` to see the code that was sent.
- To check the LED, look at it through a phone camera while sending.

## Next

- [[Scripts cron and SSH on a Raspberry Pi]]
- [[Pre-heat the summer house]]
- Reference: [Installation](https://github.com/mortenmathiasen/irlingo/blob/master/doc/installation.md), [Usage](https://github.com/mortenmathiasen/irlingo/blob/master/doc/usage.md), [Integration](https://github.com/mortenmathiasen/irlingo/blob/master/doc/integration.md)
