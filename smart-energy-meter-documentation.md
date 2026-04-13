# ARC SJEC - Smart Energy Meter (ESP8266 + PZEM-004T v3.0)
## Project Documentation

---

## 1. Project Title Page

| Field | Details |
|---|---|
| **Project Title** | IoT Smart Energy Meter with Web Dashboard |
| **Developed By** | Members of ARC-SJEC |
| **Club** | Automation and Robotics Club (ARC-SJEC) |
| **Institution** | St. Joseph Engineering College (SJEC), Mangaluru |
| **Department** | Electronics / Robotics |
| **Year** | 2025-2026 |

---

## 2. Abstract

This project implements a Wi-Fi-enabled smart energy meter using an ESP8266 microcontroller and the PZEM-004T v3.0 power monitoring module. The system measures real-time electrical parameters such as power (W) and power factor, computes cumulative energy consumption (kWh), and serves the values on a built-in web page accessible over the local network.

A fixed IP-based embedded web server is used to display live data in a clean dashboard interface. The design demonstrates practical integration of embedded sensing, local networking, and browser-based visualization for low-cost energy monitoring applications.

---

## 3. Problem Statement

Conventional utility meters and basic plug-in monitors often have limitations for project-level deployment:

- Lack of easy local web visibility for live readings.
- Difficulty in integrating power metrics with custom interfaces.
- Limited flexibility for rapid testing in labs/classrooms.
- Absence of low-cost edge computation for custom energy analytics.

A compact, wireless, and customizable meter was required to monitor power usage in real time and present it through a user-friendly dashboard.

---

## 4. Objectives

1. Measure real-time electrical power and power factor using PZEM-004T v3.0.
2. Calculate cumulative energy consumption in kWh.
3. Host a web dashboard from ESP8266 for local monitoring.
4. Enable fixed IP access for predictable network connectivity.
5. Present readings in a clear visual format with scope for logging.
6. Build a modular design suitable for academic and practical deployments.

---

## 5. System Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                              INPUT                               │
│      PZEM-004T v3.0 -> Electrical parameter measurements         │
│      (Power, Power Factor, etc.)                                │
└────────────────────────────────┬─────────────────────────────────┘
                                 │ SoftwareSerial
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                     CONTROLLER / PROCESSING                      │
│                           ESP8266                                │
│                                                                  │
│  - Reads PZEM data                                                │
│  - Calculates cumulative energy from elapsed time                 │
│  - Hosts HTTP server on port 80                                   │
│  - Generates HTML/CSS dashboard dynamically                        │
└────────────────────────────────┬─────────────────────────────────┘
                                 │ Wi-Fi LAN
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                              OUTPUT                              │
│                    Browser-based Smart Energy UI                 │
│         Power (W), Power Factor, Total Energy (kWh)             │
└──────────────────────────────────────────────────────────────────┘
```

| Layer | Components |
|---|---|
| Input | PZEM-004T v3.0 meter data |
| Controller | ESP8266 firmware logic |
| Networking | Wi-Fi with static IP configuration |
| Output | Embedded web dashboard (HTML/CSS) |

---

## 6. Components Used

### 6.1 Hardware

| # | Component | Quantity | Purpose |
|---|---|---:|---|
| 1 | ESP8266 Development Board | 1 | Main microcontroller and Wi-Fi host |
| 2 | PZEM-004T v3.0 Module | 1 | AC power parameter monitoring |
| 3 | Isolated power sensing connections | 1 set | Load-side electrical measurement |
| 4 | 5V regulated power supply | 1 | ESP8266/module powering |
| 5 | Wiring, connectors, enclosure | As needed | Interfacing and deployment |

### 6.2 Software / Libraries

| # | Library | Purpose |
|---|---|---|
| 1 | `ESP8266WiFi.h` | Wi-Fi connection management |
| 2 | `PZEM004Tv30.h` | PZEM communication and data read |
| 3 | `SoftwareSerial.h` | Serial interface for PZEM pins |
| 4 | `ESP8266WebServer.h` (included) | HTTP/web serving support |

---

## 7. Hardware Setup

### 7.1 Firmware Pin Configuration

| Definition | Pin | Function |
|---|---|---|
| `PZEM_RX_PIN` | GPIO12 | ESP8266 SoftwareSerial RX |
| `PZEM_TX_PIN` | GPIO13 | ESP8266 SoftwareSerial TX |

### 7.2 Network Configuration

| Parameter | Value in firmware |
|---|---|
| Wi-Fi SSID | Configured via `secrets.h` |
| Wi-Fi Password | Configured via `secrets.h` |
| Static IP | `192.168.140.4` |
| Gateway | `192.168.137.1` |
| Subnet | `255.255.255.0` |
| HTTP Port | `80` |

### 7.3 Functional Wiring Concept

```
Load line -> PZEM-004T measurement path
PZEM UART -> ESP8266 GPIO12/GPIO13 (SoftwareSerial)
ESP8266 -> Wi-Fi router -> Browser client
```

---

## 8. Software / Code Structure

### 8.1 Key Runtime Variables

| Variable | Role |
|---|---|
| `lastReadingTime` | Timestamp of previous reading for delta-time integration |
| `totalPowerConsumed` | Accumulated energy in Wh |
| `server` | Wi-Fi server instance listening on port 80 |

### 8.2 Main Functions

| Function | Description |
|---|---|
| `setup()` | Initializes serial, static IP, Wi-Fi, and HTTP server |
| `loop()` | Handles incoming client requests and serves dashboard HTML |
| `getPowerData()` | Reads PZEM values, computes kWh, and formats display string |

### 8.3 Energy Calculation Method

1. Read instantaneous power `P` (watts) from PZEM.
2. Compute elapsed time since last valid reading:
   `delta_t_hours = (currentMillis - lastReadingTime) / (1000 * 3600)`
3. Increment energy in watt-hours:
   `delta_E_Wh = P * delta_t_hours`
4. Convert to kWh for display:
   `E_kWh = totalPowerConsumed / 1000`

This provides cumulative energy estimation based on periodic server access/read events.

---

## 9. Working Principle

### 9.1 Boot and Network Join

1. ESP8266 starts serial communication.
2. Static IP configuration is applied.
3. Device connects to configured Wi-Fi.
4. HTTP server starts on port 80.
5. IP address is printed to serial monitor for access.

### 9.2 Live Data Request Flow

1. User opens browser and sends HTTP request to device IP.
2. ESP8266 reads PZEM values (power and power factor).
3. Firmware computes cumulative energy.
4. Dynamic HTML page is generated and returned.
5. User sees updated values on the dashboard.

### 9.3 Web Interface Behavior

- Main card displays real-time power data.
- A reset button is shown in UI.
- Data log table headers are present for extension.
- Current code does not yet persist historical log rows.

---

## 10. Results / Output

### 10.1 Functional Validation

| Test Case | Expected Behavior | Outcome |
|---|---|---|
| Wi-Fi startup | Device connects and hosts server | Successful |
| Browser access | Dashboard loads with styling and readings | Successful |
| PZEM read success | Power and PF displayed | Successful |
| Energy accumulation | kWh increases over runtime | Successful |
| Module read failure | Error message shown | Successful |

### 10.2 Dashboard Features Verified

- Clean responsive card-like UI layout.
- Live values for power, power factor, and total energy.
- Placeholders for future log-sheet integration.

---

## 11. Technical Review - Correctness Assessment

| # | Observation | Status |
|---|---|---|
| 1 | PZEM integration and data read path are correctly implemented | Correct |
| 2 | Local web server response flow is functional and stable | Correct |
| 3 | Energy integration logic is mathematically valid for elapsed-time method | Correct |
| 4 | Static IP is configured for predictable local access | Correct |
| 5 | Included header `ESP8266WebServer.h` is not currently used (code uses `WiFiServer`) | Minor cleanup note |
| 6 | UI `Reset Values` currently reloads page only; it does not reset energy accumulator in firmware | Important implementation note |
| 7 | Static IP (`192.168.140.4`) and gateway (`192.168.137.1`) are on different subnets and should be aligned for reliable routing | Network configuration note |

**Overall verdict:** The prototype is functionally successful for live local energy monitoring and provides a strong base for production-level enhancements.

---

## 12. Applications

- Classroom and lab electrical load monitoring.
- Department equipment energy tracking.
- Smart hostel/room-level power awareness.
- Prototype dashboard for campus energy analytics.
- Educational demonstration of IoT metering systems.

---

## 13. Future Improvements

| # | Improvement | Description |
|---|---|---|
| 1 | True Reset Endpoint | Implement server route to reset `totalPowerConsumed` in firmware |
| 2 | Data Logging | Store timestamped records in flash/SD/cloud and populate table rows |
| 3 | Additional Metrics | Add voltage, current, frequency, and total PZEM energy fields |
| 4 | Auto Refresh UI | Add JavaScript polling for near-real-time dashboard updates |
| 5 | Authentication | Add login/password protection for dashboard access |
| 6 | Corrected Networking | Validate and align static IP/gateway to same subnet |
| 7 | OTA Updates | Enable over-the-air firmware updates for maintenance |
| 8 | Alert Engine | Threshold-based overload or abnormal PF alerts |

---

## 14. Conclusion

The Smart Energy Meter project successfully demonstrates an IoT-enabled local monitoring platform using ESP8266 and PZEM-004T v3.0. The system acquires real-time power metrics, estimates cumulative energy use, and delivers the information through a browser-accessible dashboard.

Its low-cost architecture, simple deployment model, and expandable firmware make it suitable for educational institutions and prototype energy management setups. With future enhancements such as persistent logging, secure access control, and full backend reset/log APIs, this system can evolve into a complete smart metering solution.

---

*Documentation prepared for ARC-SJEC project records | St. Joseph Engineering College, Mangaluru*