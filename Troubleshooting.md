| Problem | Cause and fix |
|---|---|
| *Cannot connect to Valetudo* when adding | Home Assistant can't reach the robot on port 80. Open `http://<robot-ip>/` from a device in Home Assistant's network; check the firewall ([installation](Installation#network-and-firewall)). |
| The robot is not discovered | mDNS does not cross networks (VLANs). Add it by IP address. |
| *Invalid username or password* / *re-authenticate* notice | Basic auth is on in Valetudo, or its password changed ([options and authentication](Options-and-authentication)). |
| State changes arrive late (up to 30 s) | The push stream is not connected: a firewall or proxy closes long connections. Check the diagnostics (`sse_connected`). Allow the connection, or turn push off in the options to poll on purpose. |
| A setting I expect is missing | Your robot (or its Valetudo version) does not report the capability. Check `http://<robot-ip>/api/v2/robot/capabilities`. After a Valetudo update, reload the integration. |
| Room cleaning is not offered on the vacuum | The robot has no `MapSegmentationCapability`, or the map has no rooms yet. |
| *Vacuum segments have changed* repair | The robot's rooms changed. Check the area assignment of the vacuum ([room cleaning](Room-cleaning)). |
| Timers or do-not-disturb are an hour off | Valetudo stores them in UTC; after a daylight saving time change, set them again ([timers](Timers-and-do-not-disturb)). Also check Home Assistant's time zone. |
| The map card says *Entity not available: camera.…_map_data* | Rename the map camera ([map](Map#lovelace-valetudo-map-card)). |
| The firmware update fails | See [firmware updates](Firmware-updates#when-install-fails). |
| A timer's switch is unavailable | The timer was deleted in Valetudo. Remove the entity. |

## Diagnostics and debug logging

- **Diagnostics:** *Settings → Devices & services → Valetudo (REST) → ⋮ → Download diagnostics*. It contains the
  robot's capabilities, state and settings, and whether the push streams are connected. Username, password and Wi-Fi
  details are removed.
- **Debug logging:** *⋮ → Enable debug logging*, reproduce the problem, then *Disable debug logging*: the log file
  downloads.

Not listed here? Ask in the [Discussions](https://github.com/devRoemer/hass-valetudo-rest/discussions), or
[open an issue](https://github.com/devRoemer/hass-valetudo-rest/issues/new/choose) with the diagnostics.
