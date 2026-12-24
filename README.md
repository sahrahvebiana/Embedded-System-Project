# 2 Slot Smart Parking System Based on ESP32 and FreeRTOS

**Group:** Team 2 INT

## Team Members

1. Sahrah Vebiana (101022440004): Programming and Dashboard
2. Ibrahimovic (101022440007): Hardware and Scale Model
3. Fachry Muhammad Raffa (101022400284): Testing and Documentation

## Problem and Target Users
Drivers often do not know whether a parking slot is still free, and manual gates need an attendant. This system helps small parking operators (boarding houses, shophouses, offices) monitor slots and control gates automatically.

## Functional Requirements
1. Detect whether each of the 2 slots is occupied or free.
2. Open the entry gate only when a slot is free.
3. Open the exit gate when a vehicle is detected, and close it after the vehicle passes.
4. Send parking status to a ThingsBoard dashboard.

## Performance Targets
1. Vehicle arrival at the gate to servo command: 500 ms or less.
2. Slot detection accuracy: at least 90% over 40 or more trials.

## Planned RTOS Tasks
1. **SensorTask** (priority 2): reads 4 sensors in turn. Periodic, about 300 ms. Deadline: one cycle within 400 ms.
2. **GateTask** (priority 2): controls 2 gates. Triggered by notification, 50 ms wait timeout. Deadline: gate response within 500 ms.
3. **IoTTask** (priority 1): Wi-Fi, MQTT, and telemetry every 3 s. No deadline.

Tasks communicate through a mutex (shared parking data) and a task notification (SensorTask to GateTask).

## Hardware
ESP32 board, 4 HC-SR04 ultrasonic sensors, and 2 SG90 servos with a separate power supply. No lecturer's kit needed.

## Additional Feature
IoT: parking status monitoring through ThingsBoard (MQTT) in a separate task, so gate control is not blocked.

## Risk and Backup Plan
Ultrasonic readings may be unstable or interfere with each other. Backup: sequential triggering, median filter, dividers between sensors, or IR sensors for the slots.

## Links
YouTube video: (coming soon)

Wokwi simulation (optional): (none yet)
