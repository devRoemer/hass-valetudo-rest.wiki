Coming from Valetudo's MQTT integration (with or without
[hass-valetudo](https://github.com/Hypfer/hass-valetudo))? Both can run side by side, so you can switch over at your
own pace.

## What changes

- **No broker.** You can turn MQTT off in Valetudo (*Connectivity → MQTT Connectivity* in the Valetudo UI) and remove the Mosquitto
  add-on if nothing else uses it.
- **New entities.** This integration creates its own device and entities. Entity IDs follow your device name, not
  Valetudo's MQTT identifier, so automations and dashboards need the new IDs, or you give the new entities the old IDs
  (below).
- **More entities.** Everything the robot supports gets an entity: dock and cleaning settings, quirks, timers,
  do-not-disturb times, new-map handling, robot events and firmware updates. See [entities](Entities).
- **Room selection does not start cleaning.** In hass-valetudo forks, picking a room in the select starts it. Here
  it only selects; press *Clean selected room* or use [room cleaning](Room-cleaning).

## Switching over

1. [Install](Installation) this integration and add the robot. Keep MQTT running for now.
2. Compare: both devices show the same robot.
3. Note the entity IDs your automations, scripts and dashboards use.
4. Turn MQTT off in Valetudo. Then delete the MQTT device (or the whole MQTT integration, if only the robot used it).
   This frees the old entity IDs.
5. Give the new entities the old IDs where you need them: open the entity → *⚙ → Entity ID*.
6. For [lovelace-valetudo-map-card](https://github.com/Hypfer/lovelace-valetudo-map-card), the map camera must be
   called `camera.<vacuum>_map_data` (see [map](Map#lovelace-valetudo-map-card)).

## What MQTT has that this integration does not

- **Valetudo's MQTT-only extras**, such as publishing to other MQTT consumers (Node-RED flows listening on the
  broker, other home automation systems). If you need those, keep MQTT on in Valetudo; both work at the same time.
