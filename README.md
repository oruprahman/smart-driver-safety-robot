# 🚗 Smart Driver Safety & Autonomous Emergency Parking Robot

### An ESP32-Based Intelligent Driver Monitoring and Autonomous Emergency Parking System

\<p align="center">   \<b>Robotics | Embedded Systems | Driver Safety | Autonomous Systems\</b> \</p>

---

## 📌 Project Overview

The **Smart Driver Safety & Autonomous Emergency Parking Robot** is an ESP32-based robotics project designed to explore an intelligent solution for driver drowsiness detection and emergency roadside parking.

The system monitors the driver's eye condition using an IR-based eye-blink detection sensor. When prolonged eye closure is detected, the system generates an alert to warn the driver.

If the driver does not respond to the warning, the system is designed to activate an autonomous emergency response mode. Using multiple ultrasonic sensors, the robotic vehicle detects surrounding obstacles and attempts to navigate toward a safer roadside parking position.

The project is implemented using an ESP32-based control system and a 4WD robotic car platform.

**Current Development Stage:** Prototype Development.

## 🎯 Problem Statement

Driver drowsiness is an important road safety concern. A driver may lose concentration or fall asleep while driving, increasing the risk of accidents.

Conventional driver alert systems mainly focus on warning the driver. This project explores an additional safety mechanism: attempting to move a vehicle toward a safer roadside position when the driver becomes unresponsive.

The goal is to demonstrate an affordable robotic prototype that combines driver monitoring, obstacle detection, and autonomous emergency parking.

## 🎯 Project Objectives

- Detect driver drowsiness through eye-blink monitoring.
- Generate alerts when prolonged eye closure is detected.
- Monitor driver response after an alert.
- Activate an autonomous emergency response mode if the driver remains unresponsive.
- Detect surrounding obstacles using ultrasonic sensors.
- Explore autonomous roadside parking using a 4WD robotic vehicle.
- Develop a low-cost embedded systems solution for educational and research purposes.

## ✨ Key Features

### 1. Driver Drowsiness Detection

An IR-based eye-blink sensor monitors the driver's eye condition and helps identify prolonged eye closure.

### 2. Warning and Alert System

The system uses a buzzer and visual indicators to warn the driver when signs of drowsiness are detected.

### 3. Driver Response Monitoring

The system checks whether the driver responds to the warning before activating the emergency response sequence.

### 4. Autonomous Emergency Parking

If the driver remains unresponsive, the system is designed to switch to autonomous mode and attempt an emergency roadside parking maneuver.

### 5. Ultrasonic Obstacle Detection

Multiple HC-SR04 ultrasonic sensors monitor the surroundings and help identify nearby obstacles.

### 6. OLED Display

A 0.96-inch I2C OLED display is included for system status and information display.

## ⚙️ Working Principle

The proposed system follows this sequence:

1. The robotic vehicle operates in manual driving mode.
2. The IR eye-blink sensor monitors the driver's eye condition.
3. If prolonged eye closure is detected, the system generates an alert.
4. The system waits for a response from the driver.
5. If the driver remains unresponsive, autonomous emergency mode is activated.
6. Ultrasonic sensors scan the surrounding environment for obstacles.
7. The controller processes sensor information and controls the motors.
8. The robotic vehicle attempts to move toward a safer roadside position.
9. The system performs an emergency parking demonstration.

## 🧠 System Architecture

The proposed system consists of the following functional units:

### 1. Main Control Unit

- ESP32 DevKit V1
- ESP32-C3 SuperMini

### 2. Driver Monitoring Unit

- IR Eye-Blink Sensor Module
- Sunglasses Frame

### 3. Environmental Sensing Unit

- HC-SR04 Ultrasonic Sensors
- Ultrasonic Sensor Brackets

### 4. Motor Control Unit

- TB6612FNG Dual Motor Driver
- TT DC Geared Motors
- 4WD Robot Car Chassis
- Drive Wheels
- Motor Brackets

### 5. Alert and Display Unit

- Active Buzzer Module
- Mini Buzzer / Vibration Motor
- Red, Green, and Yellow LEDs
- 0.96-inch I2C OLED Display
- Push Button

### 6. Power Management Unit

- Rechargeable Battery System
- Battery Charging Module
- DC-DC Boost and Buck Converters
- Main Power Switch
- Fuse Protection

## 🔩 Complete Hardware Components

All components selected for the project are listed below.

### A. Microcontrollers

- ESP32 DevKit V1 (38-pin)
- ESP32-C3 SuperMini
- USB Data Cable

### B. Mechanical Components

- 4WD Robot Car Chassis
- Drive Wheels
- Motor Brackets
- TT DC Geared Motors
- Motor Screws and Nuts

### C. Motor Driver

- TB6612FNG Dual Motor Driver

### D. Sensors

- HC-SR04 Ultrasonic Sensors
- Ultrasonic Sensor Brackets
- IR Eye-Blink Sensor Module

### E. Battery and Power Management

- 3.7V Li-Po Battery
- TP4056 Charging Module
- 7.4V Li-ion Battery Pack
- 8.4V 2S Compatible Charger
- 5V Boost Converter
- 5V 3A Buck Converter
- 6V High-Current Buck Converter
- XT60 Battery Connector Pair
- Mini Power Switch
- Main Power Switch
- Fuse Holder
- Suitable DC Fuse

### F. Output and Alert Components

- Mini Buzzer / Vibration Motor
- Active Buzzer Module
- 0.96-inch I2C OLED Display
- Red LEDs
- Green LEDs
- Yellow LEDs
- Push Button

### G. Electronic Components

- NPN Transistor
- 1kΩ Resistors
- 2kΩ Resistors
- 220Ω Resistors
- 10kΩ Resistors
- 1000µF Capacitors
- 100nF Capacitors

### H. Prototyping and Connectivity

- Breadboard
- Zero PCB
- Male-to-Male Jumper Wire Set
- Male-to-Female Jumper Wire Set
- Female-to-Female Jumper Wire Set
- Header Pin Set
- Mini Connector / Wire Set

## 🛒 Additional Components and Materials

The following items are still required for project assembly, wiring, mounting, and demonstration.

### A. Driver Monitoring Accessories

- Sunglasses Frame

### B. Battery Charging

- 8.4V 2S Compatible Charger

### C. Electrical Connections and Wiring

- DC Terminal Connector Set
- Signal Wire Roll
- Power Wire Roll
- Heat Shrink Tube Pack
- Insulation Tape

### D. Mechanical Assembly and Mounting

- Cable Tie Pack
- Electronics Box
- Electronics Mounting Spacers
- Screw and Nut Set

### E. Workshop and Soldering Tools

- Soldering Iron
- Solder Wire
- Soldering Stand
- Wire Cutter
- Wire Stripper
- Screwdriver Set

### F. Prototype Demonstration Materials

- Parking Lane Tape
- Foam Board

## 💻 Technologies and Development Tools

- ESP32 Microcontroller
- Embedded C / C++
- Arduino IDE
- Ultrasonic Sensing
- IR-Based Eye-Blink Detection
- DC Motor Control
- Embedded Electronics
- Autonomous Robotics

## 🌍 Expected Impact

This project aims to explore an affordable approach to driver safety and emergency response automation.

Potential beneficiaries include:

- Drivers and passengers.
- Robotics and embedded systems students.
- Automotive safety researchers.
- Intelligent transportation system developers.

The project explores the gap between conventional driver warning systems and autonomous emergency response mechanisms through an affordable robotic prototype.

## 🚧 Current Development Status

**Status: Prototype Development**

The project is currently in the hardware preparation and prototype development stage.

Current development activities include:

- Hardware selection and component integration.
- ESP32-based control architecture.
- Driver drowsiness detection system development.
- Ultrasonic obstacle detection.
- Motor control and movement logic.
- Autonomous emergency parking algorithm development.

The complete system requires further integration and controlled testing.

## 🔮 Future Improvements

- Improved driver monitoring accuracy.
- More reliable driver response detection.
- Advanced obstacle avoidance algorithms.
- Improved autonomous parking navigation.
- Better roadside parking position selection.
- Advanced sensor integration.
- Real-time system monitoring.
- Improved power management and safety mechanisms.

## ⚠️ Safety Disclaimer

This project is an educational robotics prototype. It is not designed, tested, or certified for operation in real vehicles or public roads.

All autonomous movement and parking demonstrations should be performed in a controlled environment.

## 👨‍💻 Project Information

| Information       | Details                                                  |
| ----------------- | -------------------------------------------------------- |
| Project Name      | Smart Driver Safety & Autonomous Emergency Parking Robot |
| Main Controller   | ESP32                                                    |
| Platform          | 4WD Robotic Car                                          |
| Project Category  | Robotics & Embedded Systems                              |
| Application Area  | Driver Safety & Autonomous Systems                       |
| Development Stage | Prototype Development                                    |

---

\<p align="center">
&#x20; \<b>Building a smarter and safer driving future through affordable robotics and embedded intelligence.\</b>
\</p>
