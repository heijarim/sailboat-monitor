# Sailboat Sensor Monitor

A self-hosted IoT monitoring system for a sailboat based in Finland.

## What it does

Collects real-time sensor data from the boat's NMEA 2000 network and
Victron energy system, stores it on a web server, and displays it via
PHP pages.

## Architecture

```
Raspberry Pi (boat)
  ├── NMEA 2000 bus (Actisense NGT-1)
  │     ├── Wind speed / angle
  │     ├── Depth / sea temperature
  │     ├── GPS position / SOG / heading
  │     └── Engine RPM / oil pressure / coolant temp (Actisense EMU-1)
  └── Victron Cerbo GX (VRM API)
        ├── Battery voltage / current / power
        └── Solar PV voltage / power / yield

Raspberry Pi fleet (other locations)
  └── RuuviTag BLE sensors (temperature, humidity, pressure)

All data → HTTP POST → PHP endpoints → CSV storage → PHP display pages
```

## Tech stack

- **Python** — data collection scripts on Raspberry Pi
- **PHP** — receiver endpoints and display pages
- **NMEA 2000** — marine sensor network protocol
- **Victron VRM API** — energy system data
- **RuuviTag** — Bluetooth LE environmental sensors

## Repositories

| Repo | Description |
|------|-------------|
| pi-boat | Boat Pi scripts — NMEA 2000 collection, Victron API |
| pi-scripts | Common Pi scripts — RuuviTags, system metrics |
