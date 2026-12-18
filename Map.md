## The map camera

The *Map* camera shows the robot's map: rooms in different colors, walls, the robot, the dock, the path, no-go areas
and virtual walls. It is drawn in Home Assistant from the map data, so it looks like Valetudo's MQTT camera, not like
Valetudo's web interface.

The map is pushed by the robot when it changes. While the robot is docked and nothing changes, nothing is
transferred.

## lovelace-valetudo-map-card

[lovelace-valetudo-map-card](https://github.com/Hypfer/lovelace-valetudo-map-card) draws an interactive map. It
reads the raw map that the camera image carries (like Valetudo's MQTT camera does), so it works with this integration.

The card finds its entities by name: for `vacuum: staubsauger` it uses `vacuum.staubsauger` and
`camera.staubsauger_map_data`. Rename the camera to match (entity → *⚙ → Entity ID*):

| Entity | Entity ID the card expects |
|---|---|
| vacuum | `vacuum.staubsauger` |
| Map camera | `camera.staubsauger_map_data` |

```yaml
type: custom:valetudo-map-card
vacuum: staubsauger
```

## Map data in automations

`valetudo_rest.extract_map_data` returns the whole map (layers with pixels unpacked, entities, rooms) as an action
response, for scripts and templates. See [actions](Actions#valetudo_restextract_map_data).

## Estimated room

The *Estimated segment* sensor names the room the robot is in, worked out from its position on the map. Between
rooms (in a doorway) it is the nearest room. Use it for "pause the music in the room the robot is cleaning".

## New maps

Some robots build a new map when they are moved or lost, and Valetudo asks whether to keep it. While that question is
open, the *Pending map change* binary sensor is on; *Accept new map* keeps the new one, *Reject new map* the old one.
A notification when it turns on is a good idea, since the robot cleans with the old map until you decide.

*Start mapping pass* explores the home without cleaning (robots with `MappingPassCapability`). *Reset map* deletes
the map; it is disabled by default.
