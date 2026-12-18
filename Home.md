**Valetudo (REST)** brings robots running [Valetudo](https://valetudo.cloud/) into Home Assistant without an MQTT
broker. It talks to Valetudo's REST API directly, gets state and map changes pushed over Valetudo's event streams,
and creates only the entities your robot supports.

## Getting started

| Page | What's in it |
|---|---|
| [Installation](Installation) | install, add the robot, network and firewall |
| [Migrating from MQTT](Migrating-from-MQTT) | switching from Valetudo's MQTT integration, keeping entity IDs and the map card |

## Using it

| Page | What's in it |
|---|---|
| [Entities](Entities) | every entity, and which robot capability it needs |
| [Room cleaning](Room-cleaning) | `vacuum.clean_area` with Home Assistant areas, the room select, cleaning several rooms |
| [Map](Map) | the map camera, lovelace-valetudo-map-card, the estimated room, new maps |
| [Events and notifications](Events-and-notifications) | robot events (dustbin full, mop reminder, …) and answering them from a notification |
| [Timers and do-not-disturb](Timers-and-do-not-disturb) | Valetudo's timers and quiet hours, and why Valetudo stores them in UTC |
| [Firmware updates](Firmware-updates) | updating Valetudo from Home Assistant |

## Reference

| Page | What's in it |
|---|---|
| [Actions](Actions) | `clean_room`, `clean_segments`, `interact_event`, `extract_map_data`, `vacuum.send_command` |
| [Options and authentication](Options-and-authentication) | push updates on/off, basic auth, changing the robot's address |
| [How it works](How-it-works) | push streams, polling intervals, what is read when |
| [Troubleshooting](Troubleshooting) | common problems and their fixes, diagnostics, debug logging |
