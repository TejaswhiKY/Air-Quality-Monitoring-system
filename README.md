🌍 IoT Based Air Quality Monitoring System (ESP32)

An IoT-based Air Quality Monitoring System built using ESP32, MQ7, MQ135, I2C 16x2 LCD, and Buzzer, simulated using Wokwi.

This system monitors harmful gases in the air and provides real-time feedback through an LCD display and alert system.



📌 Project Description

Air pollution is a major environmental issue. This project measures gas concentration levels using MQ-series gas sensors and displays the readings on an LCD screen. If pollution exceeds safe limits, a buzzer alert is triggered.

The project is simulated and tested using the Wokwi online simulator.



🚀 Features

Real-time gas monitoring

Carbon Monoxide detection (MQ7)

Air quality detection (MQ135)

LCD display output (I2C interface)

Buzzer alert for high pollution

ESP32 based system (WiFi-ready for cloud integration)

Fully simulated in Wokwi


🛠️ Components Used

ESP32

MQ7 Gas Sensor

MQ135 Gas Sensor

16x2 I2C LCD

Buzzer

Jumper wires

Power supply (5V)



🔌 Circuit Connections
| LCD Pin | ESP32 Pin |
| ------- | --------- |
| VCC     | 5V        |
| GND     | GND       |
| SDA     | GPIO 21   |
| SCL     | GPIO 22   |


🌫️ MQ7 Sensor

| MQ7 Pin | ESP32 Pin |
| ------- | --------- |
| VCC     | 5V        |
| GND     | GND       |
| AOUT    | GPIO 34   |

🌫️ MQ135 Sensor

 | MQ135 Pin | ESP32 Pin |
| --------- | --------- |
| VCC       | 5V        |
| GND       | GND       |
| AOUT      | GPIO 35   |


🔔 Buzzer
| Buzzer Pin | ESP32 Pin |
| ---------- | --------- |
| Positive   | GPIO 25   |
| Negative   | GND       |

⚙️ Working Principle

MQ7 detects Carbon Monoxide (CO) levels.

MQ135 detects harmful gases like NH3, smoke, CO2.

ESP32 reads analog data from both sensors.

Values are displayed on the LCD screen.

If gas levels exceed predefined threshold:

Buzzer turns ON

Warning message is displayed

System continuously monitors air quality in real time.

🧪 Simulation Platform

This project was developed and tested using:

👉 Wokwi ESP32 Simulator
🔮 Future Improvements

Add AQI (Air Quality Index) calculation

Send data to ThingSpeak / Blynk / Firebase

Add temperature & humidity sensor (DHT22)

Add mobile app notification

Create web dashboard

Store historical data

🎯 Applications

Smart Homes

Industrial Pollution Monitoring

Smart Cities

Indoor Air Quality Monitoring

Environmental Research Projects
