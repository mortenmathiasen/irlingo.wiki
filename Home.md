# Welcome to the irlingo wiki

**irlingo** (formerly PIIR) sends infrared signals the way a remote control does. It runs on an **ESP32 with ESPHome** or on a **Raspberry Pi**. It ships with more than 3,000 ready-made remotes from over 550 manufacturers, including 47 air conditioner and heat pump remotes.

This wiki has step-by-step guides and worked examples. The [reference documentation](https://github.com/mortenmathiasen/irlingo/blob/master/doc/README.md) in the repository describes every option in detail.

## 1. Choose your platform

| | ESP32 + ESPHome | Raspberry Pi |
|-|-----------------|--------------|
| Best for | Home Assistant users who want entities without scripting | Scripts, cron, Node-RED, SSH, Home Assistant via `shell_command` |
| Hardware cost | about €7–10 (board + IR LED circuit) | a Pi + the same IR LED circuit |
| What you get | Buttons and climate (thermostat) entities in Home Assistant | An `irlingo` command you can call from anything |
| Guide | [[Getting started with ESP32 and ESPHome]] | [[Getting started with Raspberry Pi]] |

## 2. Pick a use case

| Use case | Platform |
|----------|----------|
| [[Supported air conditioners]]: 47 remotes for Daikin, Mitsubishi, Fujitsu, Gree, Panasonic, Samsung, Toshiba and more | both |
| [[Air conditioner thermostat in Home Assistant]] | ESP32 |
| [[Pre-heat the summer house]] | ESP32 or Pi |
| [[TV projector and amplifier buttons]] | ESP32 |
| [[Movie night scene]] | ESP32 |
| [[Air conditioner off when a window opens]] | ESP32 |
| [[Scripts cron and SSH on a Raspberry Pi]] | Pi |
| [[My remote is not in the list]] | both |

## 3. Get help

- [Troubleshooting](https://github.com/mortenmathiasen/irlingo/blob/master/doc/troubleshooting.md)
- [Open an issue](https://github.com/mortenmathiasen/irlingo/issues) if your remote is missing or something does not work.

The older MQTT-based setup is still described on [[Home Assistant]].
