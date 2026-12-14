# Intelligent PV Energy Management System

### Power-Based Dual-Axis Solar Tracking and Adaptive Load Management

## 1. Project Overview

This project explores an integrated solar photovoltaic (PV) energy management system combining solar tracking, DC-DC voltage conversion, IoT-based monitoring, battery monitoring and automatic load management.

The project brings together concepts from renewable energy, power electronics, embedded systems and the Internet of Things (IoT).

## 2. Problem Statement

Fixed solar panels maintain one orientation even as the sun's position changes. This project explores dual-axis tracking as a way to adjust panel orientation in response to changing light conditions.

It also addresses the broader challenge of monitoring generated electrical power, observing battery conditions and managing connected loads.

## 3. System Architecture and Working Principle

The project is organised into five subsystems:

### 3.1 Dual-Axis Solar Tracking
- Four light-dependent resistor (LDR) sensors are used to detect differences in light intensity.
- An Arduino Uno is described as the controller for processing sensor readings.
- Two servo motors are used to adjust the panel's horizontal and vertical orientation.

### 3.2 DC-DC Boost Converter
- An XL6009 boost converter is used to step up DC voltage.
- LM7812 and LM7806 voltage regulators are listed in the project design for regulated voltage outputs.

### 3.3 IoT-Based Monitoring
- An ESP32 is used for wireless connectivity.
- Voltage and current sensing are used to observe electrical parameters.
- ThingSpeak is identified as the cloud platform for remote monitoring.

### 3.4 Battery Monitoring
- An INA219 sensor is listed for voltage and current monitoring.
- A DS18B20 sensor is listed for temperature measurement.
- Battery monitoring is intended to help observe operating conditions.

### 3.5 Automatic Load Management
- Relay-based switching is used in the load-management concept.
- The subsystem is intended to manage connected loads according to system conditions.

> These descriptions summarise the project materials. Please verify each component, connection and implemented function against the actual hardware before using this repository as a build guide.

## 4. Technologies and Components

### Hardware listed in the project materials
- Arduino Uno
- ESP32
- LDR sensors
- MG996 servo motors
- XL6009 DC-DC boost converter
- LM7812 and LM7806 voltage regulators
- INA219 voltage/current sensor
- DS18B20 temperature sensor
- Relays
- Solar PV panel and battery system

### Software and platforms listed
- Arduino IDE
- ThingSpeak
- Embedded C/C++

Only treat a component or platform as part of the completed implementation if it was actually used and tested.

## 5. Key Project Areas

- Dual-axis solar tracking
- DC-DC voltage conversion and regulation
- IoT-based electrical parameter monitoring
- Battery voltage, current and temperature monitoring
- Relay-based load management
- Integration of renewable energy, power electronics and embedded systems

## 6. Results and Testing

The original project material mentions an approximate **34.3% average power gain** compared with a fixed-panel baseline. However, the underlying measurements, test conditions and calculation method have not yet been verified.

For that reason, this figure is recorded as an **unverified figure from the original project material**, not as a confirmed performance result.

Before presenting it as a measured outcome, add:
- The fixed-panel and tracking-panel test conditions.
- The measurement instrument and procedure.
- Voltage and current readings (or calculated power) for both configurations.
- The duration and number of test runs.
- The calculation used to obtain the percentage difference.

The project material also describes IoT monitoring and cloud updates. Add screenshots or logs showing actual tests before presenting these as validated results.

## 7. Individual Contribution

This repository currently lists multiple project contributors, but each person's individual responsibilities have not yet been documented.

**Add your own contribution here before using this repository in a resume or interview.** Be specific about the tasks you personally completed, such as:
- Hardware assembly and wiring.
- Sensor or controller interfacing.
- Circuit design or testing.
- Embedded programming.
- IoT setup or data monitoring.
- Troubleshooting, integration or documentation.

Do not list tasks that you did not personally perform.

## 8. Repository Contents

- `01_Solar_Tracking/` – Solar tracking project image/material.
- `02_Boost_Converter/` – Boost converter project image/material.
- `03_IoT_Monitoring/` – IoT monitoring project image/material.
- `04_Battery_Management_System/` – Battery monitoring project image/material.
- `05_Automatic_Load_Shedding/` – Automatic load-shedding project image/material.
- `06_Project_Documentation/` – Project presentation, report and photographs.

**Source code is not currently included in this repository.** The repository currently contains project documentation and visual material. Source code should be added only when the actual files are available and checked.

## 9. Documentation

See `06_Project_Documentation/` for the available project presentation, report and photographs. Circuit diagrams, pin connections, a system block diagram and test records can be added as separate files when they are available and verified.

## 10. Project Domains

Renewable Energy | Solar PV Technology | Power Electronics | Embedded Systems | IoT | Battery Monitoring | Automation

## 11. Contributors

- Likhith H S
- Krithik Reddy
- Likhitha J S
- Lakshmi S
- Khusi Mittal

---

## Future Improvements

- Add the original source code, if it can be recovered.
- Add verified circuit diagrams, wiring details and a system block diagram.
- Document the hardware test procedure and measured results.
- Add photographs showing the assembled system and each subsystem.
- Include a demonstration video, if available.
- Document each contributor's actual responsibilities.
