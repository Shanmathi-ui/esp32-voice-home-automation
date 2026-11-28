# 🏠 Voice-Controlled Home Automation System for Elders

![ESP32](https://img.shields.io/badge/ESP32-Access%20Point-blue)
![Arduino](https://img.shields.io/badge/Arduino-IDE-00979D?logo=arduino&logoColor=white)
![Web](https://img.shields.io/badge/Web-HTML%20%7C%20CSS%20%7C%20JS-orange)
![Status](https://img.shields.io/badge/Status-Prototype-success)

A low-cost ESP32 prototype that lets elderly users control simulated home
appliances by voice or through a web dashboard.

> Source code is not available in this repository. This page documents the design and results.


## 🎯 Problem
Manual switches can be difficult for elderly people and people with disabilities.
Many smart home products are costly or depend on cloud services.

## ✨ Features
- ESP32 creates its own Wi-Fi access point and hosts the dashboard
- Voice and button commands
- Light, fan and door status shown using LEDs
- Temperature display using an LM35 sensor
- Buzzer alert on IR motion detection

## 🔁 System Architecture
```mermaid
flowchart LR
U[Phone or Laptop] -->|HTTP requests| E[ESP32 Web Server]
T[LM35 Temperature Sensor] --> E
M[IR Motion Sensor] --> E
E --> L[Status LEDs]
E --> B[Buzzer]
E -->|Sensor data| U
```

## ⚙️ How It Works
1. The user connects to the ESP32 network and opens the dashboard.
2. A button or the Web Speech API captures the command.
3. The browser sends an HTTP request, such as `/light/on`.
4. The ESP32 sets the matching GPIO pin.
5. Sensor readings are sent back to the dashboard.

## 🧰 Components
| Hardware | Software |
|---|---|
| ESP32 development board | Arduino IDE |
| LM35 temperature sensor | Embedded C/C++ |
| IR motion sensor | ESPAsyncWebServer |
| LEDs, resistors, buzzer | HTML, CSS, JavaScript |
| Breadboard, jumper wires | Web Speech API |

## ✅ Demo Results
| Test | Result |
|---|---|
| Voice command "Light ON" | Pass |
| Fan OFF button | Pass |
| Door open LED indication | Pass |
| Live temperature display | Pass |
| Buzzer on motion | Pass |
| Multiple connected clients | Pass |

## 💰 Estimated Cost
About ₹1,260 (from the project's component estimate)

## ⚠️ Limitations
- Appliances are simulated with LEDs
- Built on a breadboard
- Voice recognition depends on browser support

## 🚀 Future Work
- Relay modules for real appliances
- Remote access using MQTT or REST APIs
- Energy monitoring
- Mobile app with notifications
