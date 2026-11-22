# Supported air conditioners

irlingo has **47 air conditioner and heat pump remotes**, all named `hvac_*`. Use them with the ESPHome climate entity (see [[Air conditioner thermostat in Home Assistant]]) or with the `irlingo` command on a Raspberry Pi.

> **Version:** the 44 remotes marked *heatpumpir* below were added after irlingo 3.2.1. Until the next release, use `source: github://mortenmathiasen/irlingo@master` in ESPHome. On a Raspberry Pi, copy the JSON file from [conf/remotes](https://github.com/mortenmathiasen/irlingo/tree/master/conf/remotes) and give its path to `--remote`.

## How to choose

1. Find your brand in the table.
2. Compare the model number of your indoor unit, or of its remote control (on the back or in the battery compartment), with the *Devices* column.
3. Several candidates? Try them one by one: switch the unit on with heat at 22 °C. The right remote makes the unit beep and react.
4. Brands not listed often use another maker's protocol. Gree, Midea and the generic ZH/LT-01 remote are common inside many brands.

## Features

All remotes except `panasonic/hvac_panasonic` have the same features:

| Feature | Values |
|---------|--------|
| `power` | `ON`, `OFF` |
| `mode` | `AUTO`, `HEAT`, `COOL`, `DRY`, `FAN` |
| `fan` | `AUTO` and speeds, e.g. `1`–`5` |
| `temperature` | the model's range, e.g. `16`–`30` |
| `vertical` | `AUTO`, `SWING`, `UP`, `MUP`, `MIDDLE`, `MDOWN`, `DOWN` |
| `horizontal` | `AUTO`, `SWING`, `MIDDLE`, `LEFT`, `MLEFT`, `MRIGHT`, `RIGHT` |

The exact values depend on the model: open the JSON file, or run `irlingo --remote <name> --help` on a Pi. The ESPHome climate entity maps these features automatically, with no `modes:` needed.

`panasonic/hvac_panasonic` has `temperature`, `mode` (with `OFF`), `option`, `fan`, `updown` and `leftright`.

## Remotes

| Brand | Remote | Devices | Source |
|-------|--------|---------|--------|
| AUX | `aux/hvac_aux` | AUX air conditioners, also Hyundai H-AR21-07H / H-AR16-09H (remote YKR-P/002E) | heatpumpir |
| Ballu | `ballu/hvac_ballu` | Ballu air conditioners | heatpumpir |
| Carrier | `carrier/hvac_carrier_mca` | Carrier MCA air conditioners | heatpumpir |
| Carrier | `carrier/hvac_carrier_nqv` | Carrier NQV, 42NQV035G / 38NYV035H2 (remote WH-L05SE) | heatpumpir, written by hand |
| Daikin | `daikin/hvac_daikin` | Daikin RXS25G2V1B / FVXS25FV1B (remote ARC452A1) | heatpumpir |
| Daikin | `daikin/hvac_daikin_arc417` | Daikin air conditioners with remote ARC417 | heatpumpir |
| Daikin | `daikin/hvac_daikin_arc480` | Daikin air conditioners with remote ARC480A14 | heatpumpir |
| Electrolux | `electrolux/hvac_electrolux_yal` | Electrolux air conditioners with remote YAL | heatpumpir |
| Fuego | `fuego/hvac_fuego` | Fuego air conditioners | heatpumpir |
| Fujitsu | `fujitsu/hvac_fujitsu_awyz` | Fujitsu Nocria AWYZ14 (remote AR-PZ2), also remotes RY3-AR and AR-RCE1E | heatpumpir |
| Gree | `gree/hvac_gree` | Gree air conditioners | heatpumpir |
| Gree | `gree/hvac_gree_yaa` | Gree YAA, e.g. Tosot T18H-SN/I and Tadiran (remote YAA1FB) | heatpumpir |
| Gree | `gree/hvac_gree_yac` | Gree air conditioners with remote YAC | heatpumpir |
| Gree | `gree/hvac_gree_yan` | Gree YAN, e.g. Vaillant VAI8 (remote YAN1F1) | heatpumpir |
| Gree | `gree/hvac_gree_yt` | Gree air conditioners with remote YT | heatpumpir |
| Hisense | `hisense/hvac_hisense_aud` | Hisense AUD (remotes Y-H1-01, Y-H1-02(E), Y-J1, Y-E4-07) | heatpumpir |
| Hitachi | `hitachi/hvac_hitachi` | Hitachi air conditioners | heatpumpir |
| Hyundai | `hyundai/hvac_hyundai` | Hyundai air conditioners (remote Y512F2), probably a generic Gree model | heatpumpir |
| Ivt | `ivt/hvac_ivt` | IVT AY-XP12FR-N (remote CRMC-A673JBEZ) | heatpumpir |
| Midea | `midea/hvac_midea` | Midea MSR1-12HRN1-QC2 (remote RG51M1/E), also Ultimate and Onnline models | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_fa` | Mitsubishi Electric FA series | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_fd` | Mitsubishi Electric MSZ FD-25 / FD-35 and FH series (remote KM09D 0052376) | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_fe` | Mitsubishi Electric FE series | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_kj` | Mitsubishi Electric KJ series | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_msc` | Mitsubishi Electric MSC-GA20VB / GA25VB / GA35VB (remote KP1A) | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_msy` | Mitsubishi Electric MSY series | heatpumpir |
| Mitsubishi | `mitsubishi/hvac_mitsubishi_sez` | Mitsubishi Electric SEZ-KDxx ducted units | heatpumpir |
| Mitsubishi Heavy | `mitsubishi_heavy/hvac_mitsubishi_heavy_fdtc` | Mitsubishi Heavy FDTCxxVF (remote PJA502A704AA) | heatpumpir |
| Mitsubishi Heavy | `mitsubishi_heavy/hvac_mitsubishi_heavy_zj` | Mitsubishi Heavy SRKxxZJ-S (remote RKX502A001C) | heatpumpir |
| Mitsubishi Heavy | `mitsubishi_heavy/hvac_mitsubishi_heavy_zm` | Mitsubishi Heavy SRKxxZM-S (remote RLA502A700B) and SRKxxZMP-S (remote RKX502A001P) | heatpumpir |
| Nibe | `nibe/hvac_nibe` | Nibe air to air heat pumps (AG-WL10-4, probably AG-WT10) | heatpumpir, written by hand |
| Olimpia | `olimpia/hvac_olimpia` | Olimpia Splendid Maestro | heatpumpir |
| Panasonic | `panasonic/hvac_panasonic` | Panasonic, e.g. JKE models; irlingo's original remote, reverse engineered from the real remote | own |
| Panasonic | `panasonic/hvac_panasonic_ckp` | Panasonic E9/E12-CKP (remote A75C2295) | heatpumpir |
| Panasonic | `panasonic/hvac_panasonic_dke` | Panasonic E9/E12-DKE (remote A75C2616) | heatpumpir |
| Panasonic | `panasonic/hvac_panasonic_eke` | Panasonic EKE air conditioners | heatpumpir |
| Panasonic | `panasonic/hvac_panasonic_jke` | Panasonic E9/E12-JKE (see also `panasonic/hvac_panasonic`) | heatpumpir |
| Panasonic | `panasonic/hvac_panasonic_lke` | Panasonic LKE air conditioners | heatpumpir |
| Panasonic | `panasonic/hvac_panasonic_nke` | Panasonic E9/E12-NKE | heatpumpir |
| Philco | `philco/hvac_philco_phs32` | Philco PHS32 | heatpumpir |
| Samsung | `samsung/hvac_samsung_aqv` | Samsung AQV12PSBN / AQV09ASA / AQV12MSAN (remote ARH-1362) | heatpumpir |
| Samsung | `samsung/hvac_samsung_fjm` | Samsung FJM, RJ040F2HXEA / 2XMH026FNEA (remote ARH-465) | heatpumpir |
| Sharp | `sharp/hvac_sharp` | Sharp AY-ZP40KR (remote CRMC-A788JBEZ) | heatpumpir |
| Toshiba | `toshiba/hvac_toshiba` | Toshiba air conditioners | heatpumpir |
| Toshiba | `toshiba/hvac_toshiba_daiseikai` | Toshiba Daiseikai, e.g. RAS-10G2KVP-E / RAS-13G2KVP-E (remote WH-TA01EE) | heatpumpir |
| Generic (ZH remotes) | `zh/hvac_zhjg01` | Air conditioners with the generic remote ZH/JG-01 | heatpumpir |
| Generic (ZH remotes) | `zh/hvac_zhlt01` | Air conditioners with the generic remote ZH/LT-01: Eurom, Chigo, Tristar, Tecnomaster, Elgin, Tekno, Proma, Sumikura, Nakatomy and others | heatpumpir |

*own*: reverse engineered from the real remote and tested on the air conditioner. *heatpumpir*: sends the same codes as the [arduino-heatpumpir](https://github.com/ToniA/arduino-heatpumpir) library for that model. Most of these have not been tried with irlingo on a real unit yet, so [please report](https://github.com/mortenmathiasen/irlingo/issues) whether yours works.

Your model is not here? See [[My remote is not in the list]].
