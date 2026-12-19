## Requirements

- Home Assistant **2026.3** or newer.
- A robot running [Valetudo](https://valetudo.cloud/). The integration was built against Valetudo 2026.10 and uses
  only the documented REST API (`/api/v2/…`), which older releases share.
- Home Assistant must reach the robot on **TCP port 80**. The robot never connects to Home Assistant.

## Install

1. **Download the integration.** Search for **Valetudo (REST)** in the Home Assistant marketplace (or HACS), download
   it and restart Home Assistant.

   The search finds it once [hacs/default#16713](https://github.com/hacs/default/pull/16713) is merged. Until then,
   add this repository first, with this button:

   [![Open this repository in your Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=devRoemer&repository=hass-valetudo-rest&category=integration)

   or by adding `https://github.com/devRoemer/hass-valetudo-rest` as a custom repository of type *Integration*.

   Without HACS: copy `custom_components/valetudo_rest` into your `config/custom_components/` folder and restart.
2. **Add the robot.** Robots in the same network are discovered (Valetudo announces itself via mDNS) and show up under
   **Settings → Devices & services**. Otherwise: **Add integration → Valetudo (REST)** and enter the robot's IP address
   or host name.
3. **Credentials** are only needed if HTTP basic auth is enabled in Valetudo (*Connectivity → Auth Settings* in the Valetudo UI). Leave
   both fields empty otherwise. See [options and authentication](Options-and-authentication).
4. **Name and area.** Give the device a name and an area. Then *Settings → Entities*, select the robot's entities,
   *⋮ → Recreate entity IDs* gives you IDs that follow your naming.

## Network and firewall

If Home Assistant and the robot are in different networks (VLANs), one rule is enough:

| From | To | Protocol / port | Why |
|---|---|---|---|
| Home Assistant | robot | TCP 80 | REST API and the push streams |

The push streams are long-lived HTTP connections from Home Assistant to the robot. A firewall that drops idle
connections after a few minutes makes the integration reconnect (it does so by itself and polls meanwhile).

Discovery needs mDNS between the networks. Without an mDNS repeater, add the robot by IP address.

## Several robots

Add each robot on its own. They are told apart by Valetudo's system ID, so changing a robot's IP address later
does not create a second device ([options and authentication](Options-and-authentication)).

## Remove

*Settings → Devices & services → Valetudo (REST) → ⋮ → Delete*. Nothing is changed on the robot.
