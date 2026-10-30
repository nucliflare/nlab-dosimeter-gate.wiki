# Dosimeter gate

Dosimeter gate is a Raspberry Pi touchscreen station for two Geiger–Müller (GM) boards. It shows live measurements, raw registers, and an operator-entered reference dose rate. A three-color tower light follows the selected board's dose rate; InfluxDB can store 90 days of readings for Grafana.

The supported target is a 64-bit Raspberry Pi 4 running Raspberry Pi OS Bookworm Desktop with labwc, a Monarco HAT, and an 800×600 touch display. The boards use Modbus addresses 1 and 2 on the HAT's RS485 bus. The tested tower wiring is DOUT1 red, DOUT2 orange, and DOUT3 green.

## Read the wiki

| Page | What it covers |
| --- | --- |
| [Use cases](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Use-Cases) | Operator and maintenance scenarios, limits, and illustrative screenshots |
| [Architecture](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Architecture) | Hardware, processes, data flow, state, and failure behavior |
| [Installation](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Installation) | Fresh Pi setup, history stack, checks, and remote access |
| [Operation](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Operation) | Touchscreen, tower settings, history, and troubleshooting |
| [Calibration and data](https://github.com/nucliflare/nlab-dosimeter-gate/wiki/Calibration-and-Data) | Dose coefficients, pulse counters, and stored fields |

## At a glance

```mermaid
flowchart LR
    GM1[GM 1] --> HAT[Monarco HAT RS485]
    GM2[GM 2] --> HAT
    HAT --> Reader[Python Modbus reader]
    Reader --> NR[Node-RED]
    NR --> UI[Touchscreen dashboard]
    NR --> Tower[Monarco tower light]
    NR --> DB[InfluxDB]
    DB --> Grafana[Grafana history]
```

The live dashboard and tower control can run without the optional history stack. Both boards are polled by one reader, so they share one serial-port owner. The tower's source is a separate setting from the board selected on screen. On the kiosk, swipe left for GM 2 or right for GM 1.

The [public GitHub repository](https://github.com/nucliflare/nlab-dosimeter-gate) contains the Node-RED flow, dashboard, device processes, provisioning scripts, calibration settings, and tests. The Modbus register map and Python backend come from a separate `nlab-modbus-devices` repository hosted on internal Gitea; fresh installations need access to it. See also the project [README](https://github.com/nucliflare/nlab-dosimeter-gate/blob/main/README.md) and [dashboard operating notes](https://github.com/nucliflare/nlab-dosimeter-gate/blob/main/dashboard/README.md).
