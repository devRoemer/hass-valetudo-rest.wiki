The *Valetudo* update entity shows the installed Valetudo version and the newest release on GitHub. It appears under
*Settings → Updates* like any other update.

## Installing

*Install* runs Valetudo's own updater: check → download → apply. The progress is shown while it downloads. When the
update is applied, the robot reboots; the integration reconnects by itself, usually within a minute or two.

Install only while the robot is docked and not cleaning.

## When install fails

| Message | Cause |
|---|---|
| *The Valetudo updater is disabled* | The updater is switched off in Valetudo (*Updater*), or the robot was installed in a way that has no updater. Update by hand. |
| *Valetudo reports no update available* | Valetudo's own check found nothing (it can lag behind the GitHub release, or the release is not for this robot). |
| *Valetudo updater error: …* | Valetudo's message, e.g. not enough space or no internet on the robot. |
| *timed out* | The download took more than 30 minutes. |

The robot needs internet access to download the update; Home Assistant only gives the commands. Release notes come
from GitHub, so Home Assistant needs internet access to show them.
