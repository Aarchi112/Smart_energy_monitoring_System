# Smart_energy_monitoring_System
IoT-based Smart Energy Monitoring System using ESP32, MQTT, FastAPI, PostgreSQL and React

## Project Overview

Smart Energy Monitor is an IoT-based application designed to monitor and analyze electricity consumption in real time. It collects energy telemetry through MQTT, processes the data using a FastAPI backend, and stores readings in a PostgreSQL database.

The application provides an interactive dashboard to visualize important electrical parameters, track energy consumption, estimate electricity costs, identify unusual power usage, and monitor connected device status.

## Key Features

- **Real-Time Energy Monitoring:** Monitor voltage, current, power, energy consumption, frequency, and power factor.
- **Interactive Dashboard:** Visualize energy usage and historical readings through charts and statistics.
- **MQTT Integration:** Receive telemetry messages from connected devices through the Mosquitto MQTT broker.
- **Energy Analytics:** Analyze consumption patterns and generate energy forecasts.
- **Anomaly Detection:** Identify unusual power consumption and generate alerts.
- **Relay Monitoring:** Monitor and manage connected device relay status.
- **Database Management:** Store telemetry readings and alerts in PostgreSQL.
- **Docker Support:** Run the application services using Docker Compose.

## Technologies Used

- **Frontend:** React, Vite
- **Backend:** Python, FastAPI
- **Database:** PostgreSQL
- **Communication:** MQTT, Mosquitto
- **Containerization:** Docker, Docker Compose
- **Hardware Integration:** ESP32 / IoT firmware

## Project Goal

The main goal of this project is to provide an intelligent and user-friendly energy monitoring solution that helps users understand electricity consumption, identify unnecessary energy usage, and make better decisions about energy efficiency.
