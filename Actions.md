The integration's own actions take a `device_id`: the robot's device. In the action editor, pick the device; in YAML,
the ID is in the address bar of the device page.

## valetudo_rest.clean_segments

Cleans several rooms ([room cleaning](Room-cleaning)).

| Field | Required | Description |
|---|---|---|
| `device_id` | yes | the robot |
| `segments` | yes | room names or IDs, e.g. `["Küche", "3"]` |
| `iterations` | no | 1–10, default 1; limited to the robot's maximum |
| `custom_order` | no | clean in the given order (robots that support it), default `false` |

## valetudo_rest.clean_room

Cleans one room: `device_id`, and `room_id` or `room_name`, optional `iterations`.

## valetudo_rest.interact_event

Answers a Valetudo event ([events](Events-and-notifications#answering-an-event)).

| Field | Required | Description |
|---|---|---|
| `device_id` | yes | the robot |
| `event_id` | yes | the event's ID (`event_id` in the event data) |
| `interaction` | no | `ok` (default), `reset`, `yes` or `no` |

## valetudo_rest.extract_map_data

Returns the map as an action response: Valetudo's map JSON with the pixels unpacked. Give `device_id` (this
integration's robot) or `entity_id` of any camera that carries a Valetudo map, also Valetudo's MQTT camera.

```yaml
action: valetudo_rest.extract_map_data
data:
  device_id: 0123456789abcdef0123456789abcdef
response_variable: map
```

## vacuum.send_command

For everything without its own entity. The commands of Valetudo's MQTT integration work the same:

| Command | Params |
|---|---|
| `segment_cleanup` | `segment_ids` (list), optional `iterations`, `customOrder` |
| `zoned_cleanup` | `zones` (list of zones as in Valetudo's API), optional `iterations` |
| `go_to` | `coordinates: {x: …, y: …}` |
| any capability name, e.g. `AutoEmptyDockManualTriggerCapability` | the JSON body of a `PUT` to that capability |

```yaml
action: vacuum.send_command
target:
  entity_id: vacuum.staubsauger
data:
  command: zoned_cleanup
  params:
    zones:
      - points:
          pA: {x: 2000, y: 2000}
          pB: {x: 2300, y: 2000}
          pC: {x: 2300, y: 2300}
          pD: {x: 2000, y: 2300}
```

The capability passthrough only accepts capabilities the robot has. Bodies are documented in the robot's API
browser: `http://<robot-ip>/swagger/`.
