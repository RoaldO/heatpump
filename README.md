# heatpump

Home Assistant integration for the ES heat pump. Two approaches — one working,
one abandoned.

## `appdaemon/` — the working solution

An [AppDaemon](https://appdaemon.readthedocs.io/) app that wraps
[myheatpump.com](https://www.myheatpump.com) (the vendor cloud dashboard):
scrapes its session, reads real-time sensor data, and writes setpoints back
through its config form. Configured entirely via `apps.yaml` — see
[`appdaemon/README`](#appdaemon) below.

Files: `appdaemon/myheatpump.py`, `appdaemon/time_predictor.py`.

> **No warranty. Use at your own risk.** Every heat-pump install is unique and
> this needs real configuration work (intercepting the site's HTTP calls in your
> browser to find parameter names, `mn`, `devid`, `session_url`).

### AppDaemon setup

1. Install AppDaemon per the official guide.
2. Copy `appdaemon/myheatpump.py` into your AppDaemon `apps/` folder.
3. Add to `apps.yaml`:

   ```yaml
   myheatpump:
     module: myheatpump
     class: MyHeatPump
     username: <myheatpump.com username>
     password: <myheatpump.com password>
     session_url: <URL that sets the JSESSIONID cookie on login>
     mn: <installation site id>
     devid: <device id within the site>
     sensors:
       sensor.your_entity_id:
         parameter: par24          # the site's sensor key
         unit_of_measurement: "°C"
         # value_mapping: {0: "off", 1: "on"}   # optional
   ```

   `session_url`, `mn`, `devid` and the `parameter` keys are all found by
   watching the network tab while logged in to myheatpump.com. Multiple sensors
   are fine; `triggers:` (same shape) writes values back.

## `hass-component/` — abandoned native integration

An earlier attempt at a proper HA custom component talking to the ES cloud API
directly (`custom_components/es/`, domain `es`, config flow, climate entity).
**Never got working** ("fails to start", last touched April 2025). Kept for
reference if the native route is ever revisited. GPL-3.0 (its own `LICENSE`),
unlike the MIT AppDaemon code.
