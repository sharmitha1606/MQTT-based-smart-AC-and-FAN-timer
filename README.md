# MQTT-based-smart-AC-and-FAN-timer
ESP32-based IoT HVAC Controller featuring MQTT communication, DHT22 sensing, OLED monitoring, thermostat automation, timer scheduling, and real-time energy analytics.
# ESP32 IoT HVAC Controller

## Overview

This project implements a complete IoT-enabled HVAC (Heating, Ventilation, and Air Conditioning) controller using an ESP32 microcontroller.

The system continuously monitors room temperature and humidity through a DHT22 sensor and automatically controls an air conditioner and ventilation fan using thermostat logic with hysteresis control. Real-time data is displayed on an OLED display and transmitted to a cloud MQTT broker for remote monitoring.

---

## Features

* Real-time temperature and humidity monitoring
* OLED dashboard display
* MQTT-based cloud communication
* Adjustable temperature setpoint
* Runtime scheduling timer
* Relay-controlled AC switching
* Stepper motor fan control
* Hysteresis-based thermostat algorithm
* Power consumption analytics
* Wi-Fi connectivity

---

## Hardware Components

| Component      | Purpose                       |
| -------------- | ----------------------------- |
| ESP32          | Main Controller               |
| DHT22          | Temperature & Humidity Sensor |
| SSD1306 OLED   | Local Display                 |
| Relay Module   | AC Control                    |
| Stepper Driver | Fan Control                   |
| Push Buttons   | Timer Adjustment              |

---

## MQTT Topics

| Topic                | Description             |
| -------------------- | ----------------------- |
| hvac/room/temp       | Room Temperature Data   |
| hvac/room/setpoint   | Desired Temperature     |
| hvac/timer/runtime   | Runtime Timer           |
| hvac/analytics/power | Estimated Power Savings |

---

## Control Logic

The HVAC system uses hysteresis control to prevent rapid relay switching.

* AC turns ON when:

Temperature > Setpoint + 0.5°C

* AC turns OFF when:

Temperature < Setpoint - 0.5°C

This improves system stability and increases relay lifespan.

---

## Power Saving Analytics

The firmware tracks:

* Total AC runtime
* Total fan runtime
* Estimated energy savings

Energy-saving statistics are published through MQTT for cloud-based monitoring and analysis.

---

## Technologies Used

* ESP32
* Arduino Framework
* MQTT
* Wi-Fi
* Embedded C++
* SSD1306 Graphics Library
* DHT Sensor Library

---

## Applications

* Smart Homes
* Hostel Rooms
* Office HVAC Automation
* Energy-Efficient Buildings
* IoT Research Projects

---

## Future Improvements

* Mobile App Dashboard
* OTA Firmware Updates
* Machine Learning Based Temperature Prediction
* Cloud Data Logging
* Voice Assistant Integration

---

## Author

Developed as an IoT and Embedded Systems project using ESP32 for intelligent HVAC monitoring and control.
