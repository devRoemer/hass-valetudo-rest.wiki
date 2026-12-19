Entities are created from what the robot reports: its **capabilities** (`/api/v2/robot/capabilities`), its
**state attributes** and its model details. If your robot lacks something below, it gets no entity for it. A select
only offers the values your robot supports.

Most settings have the entity category *configuration*, diagnostic values *diagnostic*: they appear in the device's
settings and diagnostics sections, not on auto-generated dashboards.

## Vacuum

| Feature | Needs |
|---|---|
| start, stop, pause, return home | `BasicControlCapability` |
| locate | `LocateCapability` |
| fan speed | `FanSpeedControlCapability` |
| [room cleaning](Room-cleaning) (`vacuum.clean_area`) | `MapSegmentationCapability` |
| [`send_command`](Actions#vacuumsend_command) | always |

Attributes: `status` and `status_flag` (Valetudo's raw values), `error` (while in error).

## Sensors

| Entity | Needs | Notes |
|---|---|---|
| Battery | battery state attribute | % |
| Status | always | docked, idle, cleaning, returning, paused, error, manual control, moving |
| Status flag | always | diagnostic |
| Error | always | diagnostic; translated: Valetudo's ~150 known error messages (all robot vendors), `none` when there is no error, `unknown` for a message newer than the integration. Attributes: `message` (Valetudo's English text), `vendor_error_code`, `severity_kind`, `severity_level`, `subsystem` |
| Dock status | dock status attribute | idle, emptying, cleaning, drying, … |
| Dock clean water tank, dirty water tank, dust bag, detergent | the dock has the component | ok, missing, empty, full, unknown |
| Current clean time, Current clean area | `CurrentStatisticsCapability` | of the running or last cleanup |
| Total clean time, area, count | `TotalStatisticsCapability` | |
| Wi-Fi signal, Wi-Fi SSID, IP address | `WifiConfigurationCapability` | diagnostic; IP address disabled by default |
| Map segments | `MapSegmentationCapability` | number of rooms; attribute `segments` (ID → name) |
| Estimated segment | `MapSegmentationCapability` | the room the robot is in, worked out from the map ([map](Map#estimated-room)) |
| Last event | always | attribute `unprocessed` (count) and the last 10 events ([events](Events-and-notifications)) |
| one per consumable (brushes, filter, mop, …) | `ConsumableMonitoringCapability` | remaining time or percent, diagnostic |

## Binary sensors

| Entity | Needs |
|---|---|
| Mop / Water tank / Dustbin attached | the robot supports that attachment |
| Problem | always (on while the robot is in error) |
| Pending map change | `PendingMapChangeHandlingCapability` ([map](Map#new-maps)) |

## Selects

| Entity | Needs | Values |
|---|---|---|
| Fan speed, Water usage, Operation mode | `FanSpeedControlCapability`, `WaterUsageControlCapability`, `OperationModeControlCapability` | the robot's presets, with Valetudo icons |
| Room selection | `MapSegmentationCapability` | the robot's rooms ([room cleaning](Room-cleaning#room-select-and-button)); unavailable while the map has no rooms |
| Carpet sensor mode | `CarpetSensorModeControlCapability` | off, avoid, lift, detach |
| Clean route | `CleanRouteControlCapability` | normal, quick, intensive, deep |
| Auto empty interval | `AutoEmptyDockAutoEmptyIntervalControlCapability` | off, infrequent, normal, frequent |
| Auto empty duration | `AutoEmptyDockAutoEmptyDurationControlCapability` | auto, short, medium, long |
| Mop drying time | `MopDockMopDryingTimeControlCapability` | 2–5 hours, cold, quiet |
| Mop wash temperature | `MopDockMopWashTemperatureControlCapability` | cold, warm, hot, scalding, boiling |
| one per Valetudo quirk | `QuirksCapability` | the robot's own options; name and description come from Valetudo |

The value lists above are everything Valetudo knows; each robot offers only some of them.

## Switches

| Entity | Needs |
|---|---|
| Carpet boost | `CarpetModeControlCapability` |
| Child lock | `KeyLockCapability` |
| Obstacle avoidance, Pet obstacle avoidance | `ObstacleAvoidanceControlCapability`, `PetObstacleAvoidanceControlCapability` |
| Collision avoidant navigation | `CollisionAvoidantNavigationControlCapability` |
| Obstacle images | `ObstacleImagesCapability` |
| Floor material aware navigation | `FloorMaterialDirectionAwareNavigationControlCapability` |
| Persistent map | `PersistentMapControlCapability` |
| Mop extension, Mop furniture leg handling, Mop twist | `MopExtensionControlCapability`, `MopExtensionFurnitureLegHandlingControlCapability`, `MopTwistControlCapability` |
| Mop auto drying, Camera light | `MopDockMopAutoDryingControlCapability`, `CameraLightControlCapability` |
| Auto empty | `AutoEmptyDockAutoEmptyControlCapability` (older Valetudo versions) |
| Do not disturb | `DoNotDisturbCapability` |
| one per Valetudo timer | always (timers exist in every Valetudo) ([timers](Timers-and-do-not-disturb)) |

A switch is only created when the robot answers its capability with an on/off value.

## Other platforms

| Platform | Entity | Needs |
|---|---|---|
| number | Speaker volume | `SpeakerVolumeControlCapability` |
| time | Do not disturb start / end | `DoNotDisturbCapability` |
| button | Locate | `LocateCapability` |
| button | Test speaker | `SpeakerTestCapability` |
| button | Empty dustbin | `AutoEmptyDockManualTriggerCapability` |
| button | Clean mop, Dry mop | `MopDockCleanManualTriggerCapability`, `MopDockDryManualTriggerCapability` |
| button | Clean selected room | `MapSegmentationCapability`; unavailable while the map has no rooms |
| button | Start mapping pass | `MappingPassCapability` |
| button | Accept new map, Reject new map | `PendingMapChangeHandlingCapability` |
| button | Reset map (**deletes the map**, disabled by default) | `MapResetCapability` |
| button | Reset *consumable* (disabled by default) | `ConsumableMonitoringCapability` |
| camera | Map | always ([map](Map)) |
| event | Robot event | always ([events](Events-and-notifications)) |
| update | Valetudo | always ([firmware updates](Firmware-updates)) |

## Not covered

Some Valetudo features have no sensible Home Assistant entity: manual and remote control, voice packs, Wi-Fi setup,
and editing the map (rooms, no-go zones, virtual walls). Use Valetudo's web interface for those, or
[`vacuum.send_command`](Actions#vacuumsend_command) for any capability.
