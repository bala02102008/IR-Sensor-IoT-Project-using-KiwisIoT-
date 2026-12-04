[README (1).md](https://github.com/user-attachments/files/35867713/README.1.md)
# ESP8266 IR Sensor IoT Project with KiwisIoT 📡

Build an ESP8266 IR sensor IoT project to detect objects in real time using an IR sensor, ESP8266 NodeMCU, Arduino, and KiwisIoT.

In this project, the ESP8266 reads the digital output of an IR sensor module, determines whether an object is **DETECTED** or **NOT DETECTED**, and sends the detection status to a KiwisIoT IoT dashboard over Wi-Fi.

The project demonstrates how a simple IR sensor can be connected to an ESP8266 and used for remote object monitoring through an IoT dashboard.

## 📸 Project Preview

### Hardware Setup (Real-Time)
![Real Time Circuit](images/real_time_circuit_image.jpeg)

### KiwisIoT Dashboard Output
![KiwisIoT Dashboard](images/kiwisiot_dashboard.png)

## 🚀 Project Highlights
- ESP8266-based object detection
- IR sensor digital input
- Real-time object detection
- DETECTED and NOT DETECTED status
- KiwisIoT IoT dashboard integration
- Wi-Fi-based IoT monitoring
- Arduino-based IoT project
- Suitable for student and engineering IoT projects

## 📋 Project Overview
An IR (Infrared) sensor module can detect objects by using infrared light.

The IR sensor module is connected to a digital GPIO pin of the ESP8266 NodeMCU. The ESP8266 reads the digital state of the sensor and determines whether an object is detected.

In this project, a **LOW** signal indicates that an object has been detected, while a **HIGH** signal indicates that no object is detected.

The detected status is then sent to the KiwisIoT platform using **Channel 0**.

### Project Flow
```
IR Sensor
     ↓
ESP8266 NodeMCU
     ↓
Digital Reading
     ↓
Object Detection
     ↓
DETECTED / NOT DETECTED
     ↓
Wi-Fi
     ↓
KiwisIoT
     ↓
IoT Dashboard
```

## 🔌 Circuit Diagram

| IR Sensor Module | ESP8266 NodeMCU |
|------------------|-----------------|
| VCC              | 3V3             |
| GND              | GND             |
| OUT              | Digital GPIO pin (as shown in the diagram) |

![Circuit Diagram](images/circuit_diagram.png)

## 💡 Why This Project?
This project demonstrates how a simple IR sensor can be connected to an ESP8266 and integrated with an IoT platform.

Instead of checking the sensor locally, the ESP8266 sends the detection status to KiwisIoT, allowing the status to be monitored through an IoT dashboard.

The same concept can be used as a starting point for applications such as:
- Object detection
- Entry monitoring
- Object counting systems
- Smart parking concepts
- Obstacle detection
- Automation projects
- IoT-based monitoring systems

## 🎓 What You'll Learn
By building this project, you will learn how to:
- Connect an IR sensor module to an ESP8266
- Read a digital sensor using `digitalRead()`
- Detect objects using an IR sensor
- Convert a digital sensor state into a readable status
- Send object detection data from ESP8266 to KiwisIoT
- Use a KiwisIoT channel for sensor status
- Display object detection status on an IoT dashboard
- Monitor object detection remotely over Wi-Fi

## 🔧 Components Required

| Component         | Quantity    |
|-------------------|-------------|
| ESP8266 NodeMCU   | 1           |
| IR Sensor Module  | 1           |
| Jumper Wires      | As required |
| USB Cable         | 1           |
| Computer          | 1           |

## 💻 Software Requirements
- Arduino IDE
- ESP8266 board package
- KiwisIoT Arduino library
- KiwisIoT account
- Wi-Fi connection

## Common KiwisIoT Setup
Before starting this project, complete the common **KiwisIoT Arduino Setup Guide**.

The setup guide covers:
- Arduino IDE installation
- ESP8266 board installation
- ESP8266 board selection
- KiwisIoT Arduino library installation
- KiwisIoT account setup
- Panel creation
- Topic ID
- Dashboard widgets
- Widget configuration

The common setup guide is available in the parent `esp8266` directory:

[Open the KiwisIoT Arduino Setup Guide](../README.md)

## 🛠️ Technologies Used
- ESP8266 NodeMCU
- IR Sensor Module
- Arduino IDE
- KiwisIoT Arduino Library
- KiwisIoT IoT Dashboard
- Wi-Fi
- C++ / Arduino
