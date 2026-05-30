# BLE RSSI-Based Soil Moisture Estimation

Indirect soil moisture estimation system using BLE signal attenuation (RSSI)
on ESP32 — no dedicated moisture sensor required. Designed for low-power
IoT and UAV environmental payload applications.

## Features
- BLE RSSI-based indirect sensing technique
- No dedicated moisture sensor needed
- Real-time data processing on ESP32
- Low-power wireless communication design
- Field-deployable for agricultural and IoT use cases

## Hardware
- ESP32 (BLE enabled)
- BLE beacon / transmitter module
- Power supply unit
- IDE: Arduino IDE / ESP-IDF

## How It Works
1. BLE signal is transmitted through the soil medium
2. RSSI value is captured and analyzed by ESP32
3. Signal attenuation is mapped to moisture level
4. Real-time moisture data is processed and displayed

## Applications
- Smart agriculture and irrigation
- UAV-based environmental monitoring payload
- IoT soil health monitoring systems

## Author
Thulasiraman S — Embedded Systems Engineer (R&D)
