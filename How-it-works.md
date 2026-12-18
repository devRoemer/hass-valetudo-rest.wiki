## Where the data comes from

Valetudo has a REST API (`/api/v2/…`) and two push streams as
[Server-Sent Events](https://developer.mozilla.org/docs/Web/API/Server-sent_events): one for the robot's state
attributes and one for the map. There is no WebSocket. The integration keeps both streams open and polls the rest.

| Data | How | When |
|---|---|---|
| status, battery, attachments, dock status, error | push (state stream) | the moment it changes |
| map, rooms, estimated room | push (map stream) | when the map changes (also while cleaning: the robot's position) |
| current statistics, pending map change, events | poll | every 30 s |
| settings (selects, switches, numbers, quirks), consumables, total statistics, timers, Wi-Fi, updater | poll | every 5 minutes and right after you change something |
| capabilities, presets, supported values, robot model | once | at start-up (reload the integration after a Valetudo update that adds capabilities) |

## When a stream drops

Valetudo sends a keep-alive on its streams every 5 seconds. If a stream closes (robot reboot, Valetudo restart) or
stays silent for 20 seconds (the robot left Wi-Fi without closing the connection), the integration reconnects and
fetches what changed meanwhile. While a stream is down, its data is polled instead, and reconnects are retried after
5 s, doubling up to 60 s.

When the robot is unreachable, its entities become unavailable at the next poll (within 30 s). As soon as a poll
reaches it again, everything is read at once, settings included, and the streams reconnect right away. The *Map*
camera keeps the last map in the meantime.

After a Valetudo update (from Home Assistant, from Valetudo's UI or by hand), the integration reloads itself, so new or
removed capabilities show up as entities.

## Writing

Every change in Home Assistant is a `PUT` to the robot's capability. The entity shows the new value right away and
the integration reads the robot's settings again afterwards, so the entity shows what the robot really accepted.

## Which entities are created

At start-up the integration reads the robot's capability list and creates entities for exactly those (see
[entities](Entities)). Consumables, quirks, switches, timers, dock components and attachments are created from what
the robot answers: if the robot doesn't answer one of these at start-up, or a timer is added later in Valetudo, the
entity appears as soon as the answer arrives (within 5 minutes), without a restart.

## Compared with MQTT

| | MQTT | this integration |
|---|---|---|
| broker needed | yes | no |
| connection | robot → broker ← HA | HA → robot |
| state updates | push | push |
| settings | push | poll every 5 min, and after each change |
| entities | from Valetudo's discovery messages | from the robot's capabilities |
