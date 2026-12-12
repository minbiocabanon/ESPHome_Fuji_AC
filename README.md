# ESPHome_Fuji_AC

## Hardware

Totaly inspired by FOSV [Fuji Atom Interface](https://github.com/FOSV/Fuji-Atom-Interface). Great project but I bring these improvements :
- Easier composants to weld (size >= 0603, no QFN nor LGA)
- More 'professional' schematic design : schematic more , and organized, TVS added, decoupling capacitors and datasheet recommandations added.
- More 'professional' layout design : use power plan, 4 layers stackup, and state-of-art routing rules (EMC, DFx rules,...)
- Add minors improvments : 12V/5V leds, testpoints, reverse polarity protection on 12V.

Design tools
- Altium Designer 25.8

### What does it looks like ?

<img src="Documentation/img/PCB_ESPHome_FujiAC_1.jpg" alt="PCBA top side" width="200"/>
<img src="Documentation/img/PCB_ESPHome_FujiAC_3.jpg" alt="PCBA top side" width="200"/>

<img src="Documentation/img/PCB_M5Stack_ATOM.jpg" alt="PCBA top side" width="200"/>
<img src="Documentation/img/PCB_M5Stack_ATOM3.jpg" alt="PCBA top side" width="200"/>

<img src="Documentation/img/PCB_wired_M5Stack_ATOM3.jpg" alt="PCBA top side" width="200"/>
<img src="Documentation/img/PCB_wired_M5Stack_ATOM2.jpg" alt="PCBA top side" width="200"/>







## Software

This board can run Omniflux repo [esphome-fujitsu-halcyon](https://github.com/Omniflux/esphome-fujitsu-halcyon)

### ESPHome
This project runs under ESPHome 2026.9.1 (ESPHome Device Builder add-on).

The `esphome-fujitsu-halcyon` component is pinned to commit `77dcea90` (2026-09-27):
upstream `main` may bring breaking changes and requires ESPHome >= 2026.3.
Older ESPHome versions (2025.x) are not supported by this YAML.

### YAML

The board sends a Home Assistant temperature sensor (here the living room) to the indoor unit,
instead of the wall controller or return air sensor:
- unit installer settings 42 = 01 and 48 = 01 are required,
- turn on the `Use Sensor` switch in Home Assistant (OFF at first boot),
- if no reading is received for `sensor_timeout`, the unit falls back to its own sensor.

Remove the `homeassistant` sensor and `temperature_sensor_id` if you don't need this feature.

```yaml
substitutions:
  device_name: "fuji-controller"
  friendly_name: Halcyon Controller
  device_description: Atom Lite + FOSV
  esp_board: m5stack-atom

external_components:
  - source: github://Omniflux/esphome-tzsp
  # Pinned: upstream main has breaking changes (requires ESPHome >= 2026.3)
  - source:
      type: git
      url: https://github.com/Omniflux/esphome-fujitsu-halcyon
      ref: 77dcea90be050ae5eb7607772669c789d034a5ce

# Empty packages key is rejected by ESPHome >= 2026
#packages:
#  wifi: !include common/wifi.yaml

esphome:
  name: ${device_name}
  friendly_name: ${friendly_name}
  comment: ${device_description}

esp32:
  board: ${esp_board}
  framework:
    type: esp-idf


#logger:
#  level: DEBUG

button:
  - platform: restart
    name: Restart
  - platform: safe_mode
    name: Restart (Safe Mode)

sensor:
- platform: uptime
  name: "Uptime"

# Living room temperature (SHT11 via Jeelink), sent to the indoor unit
- platform: homeassistant
  id: living_room_temperature
  entity_id: sensor.temp_int  # Replace with your own Home Assistant temperature sensor

uart:
  tx_pin: GPIO22  # Device dependent
  rx_pin: GPIO19  # Device dependent
  baud_rate: 500
  parity: EVEN

climate:
- platform: fujitsu-halcyon
  name: None  # Use device friendly_name

  # Fujitsu devices use 0 and 1, but 2-15 should also work. Must not skip addresses
  controller_address: 1  # 0=Primary, 1=Secondary
  #temperature_controller_address: 0  # Fujitsu controller address to read temperature from

  temperature_sensor_id: living_room_temperature  # ESPHome sensor to read temperature from
  # temp_int only changes every ~5.4 min (gaps up to ~27 min when stable): default 5min would always be stale
  sensor_timeout: 40min  # Unit falls back to its own sensor when no reading for this long
  #humidity_sensor: my_humidity_sensor  # ESPHome sensor to read humidity from

  #ignore_lock: true  # Ignore child/part/feature lock set on unit or primary/central remote control

  # Feature entities (opt-in since upstream breaking change)
  use_sensor:  # Switch, default OFF at first boot; needs unit settings 42=01 and 48=01
  remote_sensor:  # Keeps sensor.halcyon_controller_remote_temperature_sensor (wall controller)

  # To capture communications for debugging / analysis
  # Use Wireshark with https://github.com/Omniflux/fujitsu-airstage-h-dissector
  #tzsp:
  #  ip: 192.168.1.20
  #  protocol: 255




# Enable logging
logger:

# Enable Home Assistant API
api:
  encryption:
    key: "xxx"

ota:
  - platform: esphome
    password: "xxx"

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Test-Halcyon Fallback Hotspot"
    password: "xxx"

captive_portal:
```


### Screenshot of interface 
![Screenshot of interface](/Documentation/HA_interface.png)


## Related projects
- FOSV's [Fuji-Atom-Interface](https://github.com/FOSV/Fuji-Atom-Interface)
- Omniflux repo [esphome-fujitsu-halcyon](https://github.com/Omniflux/esphome-fujitsu-halcyon)
<!-- -->
- Aaron Zhang's [esphome-fujitsu](https://github.com/FujiHeatPump/esphome-fujitsu)
- Jaroslaw Przybylowicz's [fuji-iot](https://github.com/jaroslawprzybylowicz/fuji-iot)
- Raal Goff's [FujiHeatPump](https://github.com/unreality/FujiHeatPump)
- Raal Goff's [FujiHK](https://github.com/unreality/FujiHK)
<!-- -->
- Myles Eftos's [Reverse engineering](https://hackaday.io/project/19473-reverse-engineering-a-fujitsu-air-conditioner-unit)