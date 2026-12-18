## Timers

Every Valetudo timer gets a switch (*Timer 08:00*, or *Timer* plus the label you gave it in Valetudo). It turns the
timer on and off. Its attributes show the time, the weekdays, the action (full cleanup or rooms), the room IDs and the
pre-actions (fan speed, water usage, operation mode).

Create, edit and delete timers in Valetudo's web interface (*Timers*). New timers show up in Home Assistant within
5 minutes; a deleted timer's switch becomes unavailable and can be removed.

## Do not disturb

Robots with `DoNotDisturbCapability` get a *Do not disturb* switch and *Do not disturb start* and *end* time entities.
While do-not-disturb is on, the robot does not resume cleaning or speak in that window (what exactly is up to the
robot).

## Times are in UTC in Valetudo

Valetudo stores timer and do-not-disturb times in UTC. The integration converts them, so Home Assistant always
shows and takes your local time (Home Assistant's time zone). Valetudo's web interface converts them to your browser's
time zone, so both show the same.

Weekdays are converted as well: a timer at 00:30 local time in UTC+1 is stored as 23:30 the day before in Valetudo,
and Home Assistant shows the local day again.

**Daylight saving time:** because Valetudo stores a fixed UTC time, a timer moves by an hour in local time when
daylight saving time starts or ends. That is Valetudo's behavior; set the timer again after the switch if the hour
matters.
