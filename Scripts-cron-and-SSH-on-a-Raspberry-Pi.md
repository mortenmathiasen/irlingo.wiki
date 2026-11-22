# Scripts, cron and SSH on a Raspberry Pi

**Goal:** use irlingo on a Raspberry Pi from shell scripts, scheduled jobs, Home Assistant, Node-RED or another computer.

**You need:** irlingo installed as in [[Getting started with Raspberry Pi]].

## Example 1: Switch off the TV and the receiver together

```sh
#!/bin/sh
# tv-off.sh
irlingo -r sony/RM-ED011 -f key=KEY_POWER || exit 1
sleep 0.5
irlingo -r yamaha/RAV300 -f key=KEY_POWER
```

`irlingo` exits with 0 when the code was sent and 1 otherwise. Leave 300–500 ms between codes.

## Example 2: Volume up five steps

Each run is one button press:

```sh
for i in 1 2 3 4 5; do irlingo -r sony/RM-ED011 -f key=KEY_VOLUMEUP; sleep 0.3; done
```

## Example 3: Set the air conditioner with one argument

```sh
#!/bin/sh
# heat.sh TEMPERATURE
irlingo -r hvac_panasonic -f mode=HEAT -f temperature="$1" -f option=AUTO -f fan=AUTO \
        -f updown=AUTO -f leftright=AUTO
```

```
./heat.sh 21
```

`hvac_panasonic` switches off with `mode=OFF`. The other air conditioner remotes (see [[Supported air conditioners]]) have a separate `power` feature: give `power=ON` with every setting, and `power=OFF` to switch off. E.g. for a Daikin:

```sh
irlingo -r daikin/hvac_daikin -f power=ON -f mode=HEAT -f temperature=21 -f fan=AUTO \
        -f vertical=AUTO -f horizontal=AUTO
irlingo -r daikin/hvac_daikin -f power=OFF
```

## Example 4: Every weekday morning with a systemd timer

```ini
# /etc/systemd/system/morning-heat.service
[Unit]
Description=Heat the house in the morning

[Service]
Type=oneshot
ExecStart=/usr/bin/irlingo -r hvac_panasonic -f mode=HEAT -f temperature=21
```

```ini
# /etc/systemd/system/morning-heat.timer
[Unit]
Description=Heat the house in the morning

[Timer]
OnCalendar=Mon..Fri 06:30

[Install]
WantedBy=timers.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now morning-heat.timer
journalctl -u morning-heat.service
```

## Example 5: From another computer over SSH

```
ssh-copy-id pi@ir-pi.local
ssh pi@ir-pi.local irlingo -r sony/RM-ED011 -f key=KEY_POWER
```

## Example 6: Home Assistant on another machine

Home Assistant OS can call the Pi over SSH with [shell_command](https://www.home-assistant.io/integrations/shell_command/). In `configuration.yaml`:

```yaml
shell_command:
  tv_power: ssh -i /config/.ssh/id_ed25519 -o StrictHostKeyChecking=accept-new pi@ir-pi.local irlingo -r sony/RM-ED011 -f key=KEY_POWER
  aircon_heat: >-
    ssh -i /config/.ssh/id_ed25519 pi@ir-pi.local
    irlingo -r hvac_panasonic -f mode=HEAT -f temperature={{ temperature | int }}
    -f option=AUTO -f fan=AUTO -f updown=AUTO -f leftright=AUTO
```

Call them from a script, e.g. with the temperature from a slider:

```yaml
script:
  aircon_heat:
    sequence:
      - action: shell_command.aircon_heat
        data:
          temperature: "{{ states('input_number.aircon_temperature') }}"
```

If you want Home Assistant entities without scripting, the [[ESP32 route|Getting started with ESP32 and ESPHome]] is simpler.

## Example 7: Node-RED

Use an **exec** node with the command `irlingo` and tick "append msg.payload". Then send a payload such as:

```
-r sony/RM-ED011 -f key=KEY_POWER
```

The third output carries the exit status. Node-RED runs as your login user, so add that user to the `video` group.

## Good practice

- Don't run two irlingo commands at the same time, because the codes disturb each other.
- For air conditioners, give every setting in every command.
- The exit status tells you the code was sent, not that the device received it. IR has no reply.

Reference: [Usage](https://github.com/mortenmathiasen/irlingo/blob/master/doc/usage.md), [Integration](https://github.com/mortenmathiasen/irlingo/blob/master/doc/integration.md)
