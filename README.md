# IoT Based Weather Monitoring System

## Project Overview

The IoT Based Weather Monitoring System is a sponsored project developed using ESP32 and multiple environmental sensors for real-time weather data acquisition and remote monitoring. The system continuously monitors temperature, soil moisture, rainfall, and wind conditions and publishes the data to the Blynk Cloud platform for visualization and analysis.

## Objectives

* Monitor environmental conditions in real time.
* Enable remote weather observation.
* Provide cloud-based data visualization.
* Support smart agriculture and environmental monitoring.
* Reduce manual data collection efforts.

## Features

* Real-time weather monitoring
* Wi-Fi enabled remote access
* Blynk Cloud integration
* Mobile and web dashboard visualization
* Multi-sensor data acquisition
* Continuous environmental monitoring

## Hardware Components

* ESP32 Development Board
* DHT11 Temperature & Humidity Sensor
* LM35 Temperature Sensor
* Soil Moisture Sensor
* Tipping Bucket Rain Gauge Sensor
* Wind Sensor
* Power Supply

## Software Used

* Arduino IDE
* Embedded C
* Blynk IoT Platform
* ESP32 Wi-Fi Library

## Working Principle

1. Sensors collect environmental parameters.
2. ESP32 reads sensor values periodically.
3. Data is processed and formatted.
4. Wi-Fi transmits data to Blynk Cloud.
5. Users monitor weather conditions through mobile and web dashboards.
6. Real-time updates are displayed continuously.

## System Flow

```text
Start
  ↓
Read Sensor Data
  ↓
Process Measurements
  ↓
Connect to Wi-Fi
  ↓
Upload Data to Blynk Cloud
  ↓
Display on Dashboard
  ↓
Repeat Monitoring
```
## Parameters Monitored

* Temperature (DHT11)
* Temperature (LM35)
* Soil Moisture
* Rainfall Detection
* Wind Speed
* Humidity

## Results

* Successfully monitored weather parameters in real time.
* Achieved stable cloud connectivity using ESP32 Wi-Fi.
* Enabled remote access through Blynk mobile dashboard.
* Improved environmental data collection efficiency.
* Demonstrated practical IoT implementation for smart monitoring applications.

## Future Enhancements

* Solar-powered operation
* Data logging to cloud database
* Weather prediction analytics
* Mobile push notifications
* AI-based climate analysis

##  Applications

* Smart Agriculture
* Environmental Monitoring
* Weather Stations
* Research Projects
* IoT Education Platforms

## Author

Shreyas Sutar

## Project Status

Completed Sponsored Project (2023)
