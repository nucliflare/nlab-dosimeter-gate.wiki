# Use cases

## Watch both GM boards at the gate

An operator can leave the 800×600 kiosk on the live readout and tap **GM 1 LIVE** or **GM 2 LIVE**, or swipe right for GM 1 and left for GM 2, to choose which board's values, raw registers, and plots are shown. Both buttons retain their own connection status. The cards show pulse rate, dose rate, accumulated dose, Pi-side total pulses, high voltage, board temperature, and the shared operator reference dose rate. Tap a card or raw-register row for its recent 60-second trend. The raw register list starts hidden until **Show raw registers** is tapped.

This is useful for watching a measurement point, comparing the detectors, and seeing whether each board is responding. An offline board is shown as offline while the other can continue reporting.

![Current touchscreen layout with GM 2 selected and sample values](images/sample-touchscreen-2026-10-30.png)

*Current 800×600 touchscreen layout rendered from the app with illustrative sample values; no live measurements are shown.*

## Give a local visual indication

The tower follows GM 1 or GM 2, chosen under **Settings**. This choice is independent of the board displayed on the touchscreen. With the default boundaries:

| Selected board's fresh dose rate | Tower state |
| --- | --- |
| Below 10 µSv/h | Green |
| 10 to below 20 µSv/h | Orange |
| 20 to below 200 µSv/h | Steady red |
| 200 µSv/h or above | Flashing red, 0.25 seconds on and 0.25 seconds off |

The boundaries can be changed on the touchscreen. Missing, invalid, offline, or stale data turns all tower outputs off. **Off is not a low-dose indication.** The tower displays one board's reported dose rate. The repository does not establish physical dose calibration or certify the tower as a safety interlock.

## Inspect short and long trends

The touchscreen keeps about 60 seconds of samples in Node-RED memory, including after the page is reopened. With the optional history stack, InfluxDB stores successful polls from both boards for 90 days. Grafana shows historical series, defaults to the last 15 minutes, and refreshes every five seconds. This supports detector comparisons and reviewing an event after the touch display has been closed.

The history stack records samples only after installation. A Node-RED restart clears the 60-second buffer. An InfluxDB outage can lose queued samples if Node-RED restarts or its 3,600-reading queue fills. See [Calibration and data](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Calibration-and-Data) for field interpretation.

![Current 60-second pulse-rate plot with sample readings](images/sample-pulse-rate-plot-2026-10-30.png)

*Current touchscreen plot rendered from the app with illustrative sample readings.*

![Grafana history layout with GM 1, GM 2, and reference sample traces](images/sample-grafana-2026-10-30.png)

*Illustrative Grafana layout with generated sample traces. The amber dashed line represents the operator reference dose rate; this image contains no live measurements.*

## Enter a laboratory reference dose rate

During a calibration run, tap **Reference dose** to open the touch keypad. Enter the current source dose rate in **µSv/h**, then press **Enter value**. Digits edit a draft; they do not write on each key press. The value applies to both boards' subsequent successful samples in InfluxDB and appears as an amber line on Grafana's dose-rate panel. **Clear saved value** omits it from later samples. The reference starts empty after each Node-RED restart; it is an operator entry, not a calibrated board reading.

![Current reference-dose keypad with sample values](images/sample-reference-dose-2026-10-30.png)

*Current keypad rendered from the app with illustrative sample values; no live measurements are shown.*

## Maintain and diagnose the installation

The base and history installers each have a read-only check mode. A maintainer can use those checks, Node-RED logs, raw register values, and per-board LIVE/OFFLINE status to distinguish a detector connection problem from a dashboard or history problem. The calibration tool can preview dose coefficients without writing to a board. See [Installation](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Installation) and [Operation](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Operation).
