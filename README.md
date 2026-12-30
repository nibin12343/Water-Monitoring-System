# AquaGuardian — Smart Water Tank Monitoring & Control System

An ESP32-based IoT system for real-time overhead tank water-level tracking, water-quality analytics, and automated pump control. It integrates ultrasonic, pH, TDS, and turbidity sensors with a cookie-authenticated web dashboard served directly from the ESP32 over local Wi-Fi.

## Preview

| Hardware Prototype & Live Setup | Embedded ESP32 Dashboard (Sample Readings) |
| :---: | :---: |
| ![AquaGuardian Prototype Setup](docs/aquaguardian_prototype.jpg) | ![AquaGuardian ESP32 Dashboard](docs/aquaguardian_dashboard.png) |

## Key Features

- **Water-Level Monitoring:** Real-time level tracking using an AJ-SR04M waterproof ultrasonic sensor with 30-sample median filtering.
- **Water-Quality Analytics:** Integrated sensing for **pH** (`0–14`), **Total Dissolved Solids (TDS)** in ppm, and **Turbidity** using polynomial voltage-to-value calibration.
- **Embedded Web Dashboard:** Live gauges, historical trend charts, pump controls, and a computed water purity score served directly from `FRONT_END.h`.
- **Session Authentication:** Cookie-based login protection for dashboard access and pump control endpoints.
- **Dual-Mode Pump Control:** Automatic hysteresis switching or manual browser override, persisted via ESP32 NVS (`Preferences.h`).

## Hardware Architecture

| Component | Description |
| :--- | :--- |
| **ESP32** | Dual-core microcontroller with integrated Wi-Fi |
| **AJ-SR04M** | Waterproof ultrasonic sensor for tank water-level measurement |
| **Analog pH Probe** | Acidity/alkalinity sensor (`0–14` range) |
| **TDS Module** | Dissolved solids sensor (ppm) for purity tracking |
| **Turbidity Sensor** | Suspended-particle sensor via optical refraction |
| **Relay Module** | Pump switching interface (Active LOW) |

### Pin Configuration

```cpp
#define TRIG_PIN  5    // Ultrasonic Trigger
#define ECHO_PIN  18   // Ultrasonic Echo
#define PH_PIN    34   // Analog pH Input
#define TDS_PIN   35   // Analog TDS Input
#define TURB_PIN  32   // Analog Turbidity Input
#define PUMP_PIN  23   // Relay Control (Active LOW)
```

## System Logic

### 1. Pump Control Logic
State-machine hysteresis prevents short-cycling of the pump:
- **Auto Mode:**
  - **ON:** Triggered when water level falls below `20%`.
  - **OFF:** Triggered when water level reaches the user-defined target threshold (default: `75%`).
- **Manual Mode:** Overrides automated sensor switching via the dashboard or REST API.

### 2. Signal Processing
- **Median Filtering:** 30-sample rolling window to suppress noise in turbulent water.
- **Polynomial Estimation:** Voltage-to-value calibration curves for TDS and turbidity readings.
- **Temperature Compensation:** Planned enhancement to stabilize pH and TDS drift.

### 3. Water Purity Scoring
Aggregates live sensor readings into a composite score (`0–100`):
- **Good / Excellent:** Optimal pH (`6.5–8.5`), low TDS, high clarity.
- **Fair:** Minor deviations in one or more quality parameters.
- **Poor:** Critical contamination or abnormal levels requiring attention.

## Embedded REST API

The ESP32 hosts a local HTTP server exposing the following routes:

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/` | `GET` | Login page |
| `/login` | `POST` | Authenticate user and set session cookie |
| `/dashboard` | `GET` | Main monitoring dashboard (cookie required) |
| `/data` | `GET` | Real-time sensor readings JSON (cookie required) |
| `/setlevel` | `GET` | Update target fill threshold (e.g., `/setlevel?v=85`) |
| `/pump` | `POST` | Switch mode (`auto`/`manual`) and pump state |
| `/logout` | `GET` | Clear session cookie and return to login |

## Setup & Deployment

1. **Toolchain:** Install VS Code + PlatformIO or the Arduino IDE with ESP32 board support.
2. **Libraries:** Ensure `WiFi.h`, `WebServer.h`, and `Preferences.h` (NVS storage) are available.
3. **Configuration:** Set your Wi-Fi `ssid`/`password` and dashboard credentials in `water_monitor(HARDWARE).ino`.
4. **Calibration:**
   - Submerge the pH probe in a `pH 7.0` buffer solution to verify the voltage offset.
   - Measure the empty and full tank distances (`EMPTY_DISTANCE_CM`, `FULL_DISTANCE_CM`) for the ultrasonic baseline.
5. **Flash & Run:** Upload the sketch to the ESP32 and open the local IP address printed on the Serial Monitor.

## Future Roadmap

- MQTT telemetry for Home Assistant or cloud dashboards
- Over-the-Air (OTA) firmware updates over Wi-Fi
- Deep-sleep power optimization for battery/solar deployments
