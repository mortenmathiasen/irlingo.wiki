Home assistant

To activate PIIR transmission from HomeAssistant you need to have a UI-component that trigger PIIR, e.g. you could make an Climate UI-component:


> climate:
>   - platform: mqtt
>     name: "HVAC"
>     min_temp: 8
>     max_temp: 30
>     modes:
>       - auto
>       - heat
>       - cool
>       - fan_only
>       - "off"
>     swing_modes:
>       - auto
>       - horisontal
>       - vertical
>       - off
>     fan_modes:
>       - auto
>       - powerful
>       - quiet
>       - very high
>       - high
>       - medium
>       - low
>       - very low
>     power_command_topic: "hvac/power/set"
>     mode_command_topic: "hvac/mode/set"
>     temperature_command_topic: "hvac/temperature/set"
>     fan_mode_command_topic: "hvac/fan/set"
>     swing_mode_command_topic: "hvac/swing/set"
>     precision: 1.0


