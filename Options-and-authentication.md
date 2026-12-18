## Options

*Settings → Devices & services → Valetudo (REST) → ⚙*:

| Option | Default | Description |
|---|---|---|
| Use push updates (SSE) for state and map | on | Off: state and map are polled every 30 s instead ([how it works](How-it-works)). Turn it off only if something between HA and the robot breaks long-lived connections. |

## HTTP basic auth

Valetudo can protect its web interface and API with a username and password (*Connectivity → Auth Settings* in the
Valetudo UI). The integration supports it:

- **Adding the robot:** enter username and password; leave both empty without auth.
- **Turning auth on later:** Home Assistant notices the next request fails and asks you to *re-authenticate*
  (*Settings → Devices & services*, a notice on the integration). Enter the new credentials there; nothing else
  changes.
- **Changing the password:** the same re-authentication prompt appears.
- **Turning auth off:** use *Reconfigure* (below) and leave both fields empty.

Basic auth over plain HTTP is not encrypted: anyone who can read the traffic between Home Assistant and the robot
sees the password. Keep the robot in a network you trust.

## Changing the robot's address

*⋮ → Reconfigure* changes host, username and password. Home Assistant checks that the new address is the same robot
(by Valetudo's system ID) and refuses a different one, so entities, history and automations stay.

If you give the robot a fixed IP address (DHCP reservation), this is never needed. Discovery also updates the address
by itself when the robot shows up under a new one.
