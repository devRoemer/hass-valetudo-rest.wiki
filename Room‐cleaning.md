Room cleaning needs a robot with `MapSegmentationCapability` and a map with rooms (Valetudo calls them segments).
There are three ways to clean rooms.

## Home Assistant areas (`vacuum.clean_area`)

Home Assistant 2026.3 brought room cleaning to the vacuum entity: you assign your Home Assistant areas to the
robot's rooms once, and automations and scripts then clean by area.

1. Open the vacuum entity's settings (*⚙*).
2. Assign each robot room to a Home Assistant area. Several rooms may go to one area.
3. Clean:

```yaml
action: vacuum.clean_area
target:
  entity_id: vacuum.staubsauger
data:
  cleaning_area_id:
    - kitchen
    - living_room
```

The rooms are cleaned in the order given, if the robot supports a custom order; otherwise in the robot's order.

**When the map changes** (rooms split, merged, renamed, or a new map), Home Assistant shows a repair: *Vacuum segments have
changed for vacuum.…*. Open the area assignment again and check it; the repair disappears when you save.

## Actions by room name or ID

```yaml
action: valetudo_rest.clean_segments
data:
  device_id: 0123456789abcdef0123456789abcdef
  segments:
    - Küche
    - "3"
  iterations: 2
  custom_order: true
```

Rooms can be given by name (case doesn't matter) or by ID. Unknown names fail with a list of the rooms the robot
has. `iterations` is limited to what the robot supports. `valetudo_rest.clean_room` does the same for one room
(`room_id` or `room_name`). See [actions](Actions).

The room IDs and names are in the attribute `segments` of the *Map segments* sensor.

## Room select and button

The *Room selection* select lists the robot's rooms; *Clean selected room* starts it. Selecting alone does not start
anything, so a dashboard tap cannot start the robot by accident. Rooms with the same name show their ID:
`Bad (3)`.

## Zones and go-to

Zone cleaning and driving to a point have no Home Assistant entity, because the coordinates depend on the map. Use
[`vacuum.send_command`](Actions#vacuumsend_command) with `zoned_cleanup` or `go_to`; Valetudo's web interface shows
coordinates when you draw a zone.
