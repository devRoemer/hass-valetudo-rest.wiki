Valetudo keeps a list of events the robot raised: the dustbin is full, the mop should be removed, a consumable is used
up, an error, a new map, a Valetudo update. The integration turns them into Home Assistant events.

## The event entity

*Robot event* fires once for each new event, oldest first. Events that were already there when Home Assistant
started are not fired again. Its event types:

| Event type | Valetudo event |
|---|---|
| `dust_bin_full` | `DustBinFullValetudoEvent` |
| `mop_attachment_reminder` | `MopAttachmentReminderValetudoEvent` |
| `consumable_depleted` | `ConsumableDepletedValetudoEvent` (data: `type`, `sub_type`) |
| `error` | `ErrorStateValetudoEvent` (data: `message`) |
| `missing_resource` | `MissingResourceValetudoEvent` (data: `message`) |
| `pending_map_change` | `PendingMapChangeValetudoEvent` |
| `valetudo_updated` | `ValetudoUpdatedValetudoEvent` |
| `runtime_error` | `ValetudoRuntimeErrorValetudoEvent` |
| `other` | anything a newer Valetudo adds |

Every event carries `event_id` and `timestamp`; other fields of the Valetudo event are added in snake_case.

The *Last event* sensor shows the newest event and, as attributes, how many are unprocessed and the last 10.

## A notification

```yaml
triggers:
  - trigger: state
    entity_id: event.staubsauger_robot_event
    attribute: event_type
    to: dust_bin_full
actions:
  - action: notify.mobile_app_phone
    data:
      message: The robot's dustbin is full.
```

`to:` matches the event type; without it, the automation runs for every event.

## Answering an event

In Valetudo, an event is *processed* when you answer it (*ok*, or *yes*/*no* for questions like a new map, *reset* for
a consumable). `valetudo_rest.interact_event` does that from Home Assistant, for example from a notification button:

```yaml
triggers:
  - trigger: state
    entity_id: event.staubsauger_robot_event
    attribute: event_type
    to: consumable_depleted
actions:
  - action: notify.mobile_app_phone
    data:
      message: "Consumable used up: {{ trigger.to_state.attributes.type }}"
      data:
        actions:
          - action: VALETUDO_RESET
            title: I replaced it
  - wait_for_trigger:
      - trigger: event
        event_type: mobile_app_notification_action
        event_data:
          action: VALETUDO_RESET
    timeout: "24:00:00"
    continue_on_timeout: false
  - action: valetudo_rest.interact_event
    data:
      device_id: 0123456789abcdef0123456789abcdef
      event_id: "{{ trigger.to_state.attributes.event_id }}"
      interaction: reset
```

Which interactions an event accepts is decided by Valetudo; a wrong one fails with Valetudo's message.
