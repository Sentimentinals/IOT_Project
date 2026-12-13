# Core IoT System Integrated with AI/ML

An ESP32-based IoT system that combines real-time environmental monitoring, automated device control, cloud communication, and AI-powered interaction.

This project was developed as an academic assignment to explore the integration of **Core IoT, Embedded Systems, Real-Time Operating Systems (RTOS), and Artificial Intelligence/Machine Learning (AI/ML)**.

## Overview

The system uses a YoloUNO development board (ESP32-based) to collect environmental data from multiple sensors, process sensor readings, and control connected devices.

It integrates several technologies to provide intelligent monitoring and interaction:

- **Environmental Monitoring:** Collects temperature, humidity, light intensity, soil moisture, and flame detection data.
- **Automated Control:** Controls connected hardware such as LEDs and a water pump based on sensor readings and system conditions.
- **IoT Communication:** Connects the embedded device to the Core IoT platform through Wi-Fi and MQTT for telemetry and remote control.
- **TinyML:** Explores machine learning inference on resource-constrained embedded hardware.
- **Computer Vision:** Uses hand gesture recognition to provide an alternative interface for controlling IoT devices.

The firmware uses FreeRTOS to organize system functionality into independent concurrent tasks, improving modularity and allowing multiple operations to run simultaneously.

## System Architecture

The project consists of three main layers:

### 1. Embedded System Layer

The YoloUNO board acts as the central controller, handling sensor acquisition, data processing, device control, and communication.

Key responsibilities:
- Collect data from connected sensors.
- Process and evaluate environmental conditions.
- Manage system states and alerts.
- Control connected actuators.
- Execute TinyML-related functionality.
- Communicate with the IoT platform.

### 2. IoT Communication Layer

The embedded device connects to the Core IoT platform through Wi-Fi.

Communication responsibilities:
- Transmit sensor readings and system status.
- Send event notifications and alerts.
- Receive remote control commands.
- Exchange data using JSON and MQTT.

### 3. AI/ML Interaction Layer

The project explores two approaches to AI integration:

- **TinyML:** Machine learning functionality designed to execute directly on the ESP32.
- **Hand Gesture Recognition:** A Python-based computer vision application that recognizes hand gestures and translates them into IoT control commands through MQTT.

### Architecture Diagram

```mermaid
flowchart TD
    A[Environmental Sensors] --> B[YoloUNO / ESP32]
    B --> C[FreeRTOS Tasks]
    C --> D[Sensor Processing]
    C --> E[Device Control]
    C --> F[TinyML Processing]

    D --> G[JSON Telemetry]
    G --> H[Wi-Fi / MQTT]
    H <--> I[Core IoT Platform]

    J[Webcam] --> K[OpenCV + MediaPipe]
    K --> L[Hand Gesture Recognition]
    L --> M[MQTT Commands]
    M --> H

    E --> N[LEDs / Water Pump / OLED]
```

## Hardware Components

| Component | Function |
|---|---|
| YoloUNO (ESP32-based) | Main embedded controller |
| DHT20 | Temperature and humidity measurement |
| Light Sensor | Ambient light measurement |
| Moisture Sensor | Soil moisture monitoring |
| Flame Sensor | Fire detection |
| SSD1306 OLED | Displays sensor readings and system status |
| LEDs / NeoPixel | Visual indicators and alerts |
| Water Pump | Automated water control |
| Webcam | Captures images for hand gesture recognition |

## Software and Technologies

| Category | Technologies |
|---|---|
| Programming Languages | C++, Python |
| Embedded Framework | Arduino |
| Development Environment | PlatformIO |
| Real-Time Operating System | FreeRTOS |
| IoT Platform | Core IoT |
| Communication Protocols | Wi-Fi, MQTT |
| Data Format | JSON |
| Computer Vision | OpenCV, MediaPipe |
| Machine Learning | TinyML |
| Python Libraries | NumPy, Paho MQTT |

## Project Structure

```text
IOT_Project/
│
├── TinyML_ESP32-main/
│   └── TinyML implementation for ESP32
│
├── YoloUNO_DHT20_Lab2/
│   ├── src/
│   │   └── Main firmware and FreeRTOS tasks
│   ├── include/
│   ├── lib/
│   └── platformio.ini
│
├── YoloUNO_PlatformIO-RTOS_Project/
│   ├── src/
│   ├── include/
│   ├── lib/
│   └── platformio.ini
│
├── hand_gesture_reg/
│   └── Python-based hand gesture recognition
│
├── export.csv
│
└── README.md
```

### Module Descriptions

| Module | Description |
|---|---|
| `YoloUNO_DHT20_Lab2` | Main IoT firmware for environmental monitoring, sensor processing, automated control, OLED display, and Core IoT communication. |
| `YoloUNO_PlatformIO-RTOS_Project` | PlatformIO-based embedded development project focusing on the YoloUNO board and FreeRTOS. |
| `TinyML_ESP32-main` | TinyML implementation and experiments targeting ESP32 hardware. |
| `hand_gesture_reg` | Python application for recognizing hand gestures and sending device control commands through MQTT. |

## Key Features

### Environmental Monitoring

The system collects environmental measurements from multiple sensors:

- Temperature and humidity monitoring using DHT20.
- Ambient light monitoring.
- Soil moisture monitoring.
- Flame detection for fire alerts.

Sensor readings are processed by the embedded firmware and used to determine the current environmental and system conditions.

### Real-Time Task Management

The embedded firmware uses FreeRTOS to separate system functionality into independent tasks.

Examples include:

- LED and NeoPixel control.
- Temperature and humidity monitoring.
- Sensor data logging.
- Light and moisture monitoring.
- Flame detection.
- Water pump control.
- Core IoT communication.
- TinyML processing.

Synchronization mechanisms such as mutexes are used to protect shared resources, including I2C communication.

### OLED Display and Alert Management

The SSD1306 OLED provides a local interface for monitoring the system.

It displays environmental readings and system status, including different operating conditions such as normal, warning, critical, and fire-alert states.

### Core IoT Integration

The system connects to the Core IoT platform through Wi-Fi and MQTT-based communication.

It supports:
- Sensor telemetry transmission.
- JSON-formatted data exchange.
- System status updates.
- Event notifications.
- Remote device control.

### TinyML Integration

The project explores running machine learning functionality on ESP32 hardware.

TinyML enables inference on embedded devices without requiring every processing operation to be performed by a remote server.

### Hand Gesture Recognition

The computer vision module provides gesture-based interaction with the IoT system.

Its workflow:

1. Capture video using OpenCV.
2. Detect hand landmarks using MediaPipe.
3. Analyze hand landmark positions.
4. Classify recognized gestures.
5. Publish corresponding MQTT commands.

Currently implemented gesture mappings:

| Gesture | Command | Action |
|---|---|---|
| Closed Fist | `FAN_OFF` | Turn off the fan |
| Open Palm | `FAN_ON` | Turn on the fan |

The application also implements gesture-change detection and a cooldown mechanism to reduce unnecessary MQTT messages.

## Getting Started

### Prerequisites

**Embedded Development**
- Visual Studio Code
- PlatformIO IDE extension
- YoloUNO development board
- Required sensors and peripheral components

**Python Development**
- Python 3.x
- Webcam
- Required Python packages

### 1. Clone the Repository

```bash
git clone https://github.com/Sentimentinals/IOT_Project.git

cd IOT_Project
```

### 2. Run the Embedded Firmware

1. Open the `YoloUNO_DHT20_Lab2` directory in Visual Studio Code.
2. Ensure the PlatformIO extension is installed.
3. Connect the YoloUNO board to your computer.
4. Configure the required Wi-Fi and Core IoT connection settings.
5. Build and upload the firmware using PlatformIO.

### 3. Run the Hand Gesture Recognition Module

Navigate to the gesture recognition directory:

```bash
cd hand_gesture_reg
```

Install the required Python dependencies:

```bash
pip install opencv-python mediapipe numpy paho-mqtt
```

Configure the MQTT connection settings before running the application.

Run the Python application using its entry-point script.

**Note:** The exact entry-point filename and configuration requirements should be checked in the corresponding module.

## Future Improvements

Potential directions for extending the project include:

- Improving sensor calibration and environmental monitoring accuracy.
- Expanding automated control logic and device management.
- Improving TinyML model optimization for resource-constrained hardware.
- Integrating additional AI models for intelligent environmental analysis.
- Enhancing the IoT dashboard and remote monitoring interface.
- Improving communication reliability and security.

## Acknowledgements

Developed as an academic project exploring the integration of Core IoT, Embedded Systems, FreeRTOS, and AI/ML.

**Repository:** [Sentimentinals/IOT_Project](https://github.com/Sentimentinals/IOT_Project)
