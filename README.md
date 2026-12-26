# Intelli Plug: Phantom Load Detector and Energy Meter

An IoT smart plug prototype that measures the electricity a device uses, detects phantom (standby) load, and switches the power off through a relay. Readings appear on an LCD and on a live cloud dashboard.

**Published paper:** *Intelli Plug: Smart Energy Budgeting and Adaptive Phantom Load Killer*, International Journal of Research Publication and Reviews (IJRPR), Volume 6, Issue 12, December 2025.

![Intelli Plug prototype measuring a load of about 100 W](images/prototype-100w-load.jpg)

## What it does

- Measures voltage, current, power, energy and power factor
- Shows live readings on a 16x2 LCD
- Sends the readings to a cloud dashboard with relay status, relay control and alerts
- Detects phantom load and displays "PHANTOM LOAD! Power OFF"

## Working proof

### Phantom load detected
![LCD showing PHANTOM LOAD, Power OFF](images/lcd-phantom-load-power-off.jpg)

### Live cloud dashboard
![Dashboard showing 237.8 V, 0.44 A, 103.5 W and power factor 0.99](images/cloud-dashboard.jpg)

### Small load: LED lamp
![LED lamp lit, with the LCD reading about 3 W](images/led-lamp-load.jpg)

### LCD readings
![LCD showing 238.50 V, 3.10 W and power factor 1.00](images/lcd-live-readings.jpg)

### Startup and Wi-Fi connection
![LCD showing SMART PLUG IoT, Connecting](images/lcd-connecting.jpg)

## Readings seen in the photos

| Load | Voltage | Current | Power | Shown on |
|---|---|---|---|---|
| Larger load | 237.8 V | 0.42 A | 100.1 W | LCD |
| Larger load | 237.8 V | 0.44 A | 103.5 W | Dashboard |
| LED lamp | 238.5 V | 0.00 A* | 3.1 to 3.2 W | LCD |

*The lamp's current is too small for the two decimal places on the LCD.

## Hardware

| Part | Purpose |
|---|---|
| ESP32 development board | Main controller and Wi-Fi |
| PZEM-004T V4.0 energy meter with current transformer | Measures the mains supply and load |
| Relay module | Connects and disconnects the load |
| 16x2 LCD | Local display |
| Real-time clock module | Timekeeping |
| Buzzer | Sound alerts |
| Breadboard power supply | Low-voltage power |
| Socket and switch box | Connects the appliance |

## How it works

```mermaid
flowchart LR
    A[Mains supply] --> B[Energy meter and current transformer]
    B --> C[ESP32]
    C --> D[16x2 LCD]
    C --> E[Cloud dashboard]
    C --> F[Buzzer]
    C --> G[Relay]
    G --> H[Appliance]
```

## Publication certificate

![IJRPR certificate of acceptance and publication](images/publication-certificate.jpg)

## Status

Working hardware prototype. This repository documents the build and its results. The firmware is not included.

> **Safety:** this project uses 230 V mains. The photos show an open test board, which must not be touched while powered. A finished unit needs a closed, insulated enclosure.

## Author

Hithesh S Gowda, Electrical and Electronics Engineering, RRCE Bengaluru
