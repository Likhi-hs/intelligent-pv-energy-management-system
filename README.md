# Intelligent PV Energy Management System

### Power-Based Dual-Axis Solar Tracking and Adaptive Load Management

## 1. Project Overview

The Intelligent PV Energy Management System is designed to improve solar energy utilisation through automated solar tracking, efficient power conversion, IoT-based monitoring, battery management and adaptive load control.

The system integrates embedded controllers, sensors and power electronics to create an intelligent solar energy management solution.

## 2. Problem Statement

Conventional fixed solar panels cannot continuously maintain an optimal orientation towards the sun, which can reduce the amount of solar energy captured.

Additionally, monitoring energy generation, managing battery conditions and controlling connected loads require efficient and integrated solutions.

This project addresses these challenges through automatic dual-axis solar tracking, real-time monitoring, battery management and automatic load shedding.

## 3. System Working Principle

The system consists of five major subsystems:

**1. Dual-Axis Solar Tracking**
- Four LDR sensors detect variations in sunlight intensity.
- Arduino Uno processes sensor readings.
- Two servo motors adjust the panel's horizontal and vertical orientation.

**2. DC-DC Boost Converter**
- XL6009 boost converter increases the generated DC voltage.
- LM7812 and LM7806 voltage regulators provide dedicated voltage outputs.

**3. IoT-Based Monitoring**
- ESP32 enables wireless data communication.
- Voltage and current sensors measure electrical parameters.
- ThingSpeak cloud platform enables remote monitoring of voltage, current and power.

**4. Battery Management System**
- INA219 monitors battery voltage and current.
- DS18B20 measures battery temperature.
- Monitoring and protection mechanisms help improve battery reliability.

**5. Automatic Load Management**
- Load shedding and relay-based control help manage connected electrical loads according to system requirements.

## 4. Technologies and Components Used

### Hardware
- Arduino Uno
- ESP32 Microcontroller
- LDR Sensors
- Servo Motors (MG996)
- XL6009 DC-DC Boost Converter
- LM7812 and LM7806 Voltage Regulators
- INA219 Current and Voltage Sensor
- DS18B20 Temperature Sensor
- Relays and Battery System
- Solar PV Panel

### Software and Platforms
- Arduino IDE
- ThingSpeak IoT Cloud Platform
- Embedded C/C++

## 5. Key Features

- Automatic dual-axis solar tracking.
- Improved solar energy capture through continuous panel positioning.
- DC voltage boosting and regulated power outputs.
- Real-time IoT-based electrical parameter monitoring.
- Battery voltage, current and temperature monitoring.
- Automatic load management and load shedding.
- Integration of renewable energy, embedded systems and IoT technologies.

## 6. Project Results

The experimental evaluation reported approximately 34.3% average power gain compared with a fixed-panel baseline.

The IoT monitoring implementation also demonstrated real-time data updates and cloud-based performance monitoring.

## 7. My Contribution

**[Add your actual individual responsibilities here.]**

Describe the subsystems you worked on, hardware integration, programming, testing and troubleshooting.

## 8. Repository Contents

- `01_Solar_Tracking/` – Solar tracking diagrams, photographs and related files.
- `02_Boost_Converter/` – Boost converter diagrams and photographs.
- `03_IoT_Monitoring/` – IoT monitoring diagrams and photographs.
- `04_Battery_Management_System/` – Battery monitoring documentation.
- `05_Automatic_Load_Shedding/` – Load management documentation.
- `06_Project_Documentation/` – Project report, presentation and system diagrams.

*Source code and additional technical files will be added as they are organised.*

## 9. Project Documentation

Refer to the `06_Project_Documentation` folder for the detailed project report, presentation and system architecture diagrams.

## 10. Project Domain

Embedded Systems | Renewable Energy | Solar PV Technology | Power Electronics | IoT | Battery Management Systems | Automation

## 11. Contributors

Likhith H S
Krithik Reddy
Likhitha J S
Lakshmi S
Khusi Mittal