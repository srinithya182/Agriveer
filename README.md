# AGRIVEER | Alert and Predict

### IoT-Based Smart Irrigation and Precision Agriculture System

![IoT](https://img.shields.io/badge/Internet_of_Things-008080)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Agriculture](https://img.shields.io/badge/Precision_Agriculture-228B22)

## Overview

AGRIVEER (Alert and Predict) is an IoT-based smart irrigation
and crop monitoring project designed to support data-driven
agricultural decision-making.

The project combines embedded systems, agricultural sensors,
wireless communication, cloud-based data management, and
interactive visualization to monitor farmland conditions.

The broader system aims to help farmers understand soil
conditions, identify areas requiring attention, optimize
irrigation decisions, and improve resource utilization.

The current repository preserves the ESP32 Wi-Fi communication
prototype and a React-based agricultural monitoring dashboard.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Hardware Components](#hardware-components)
- [Technology Stack](#technology-stack)
- [Embedded System Implementation](#embedded-system-implementation)
- [Wireless Communication](#wireless-communication)
- [Cloud Data Management](#cloud-data-management)
- [Monitoring Dashboard](#monitoring-dashboard)
- [Weather Integration](#weather-integration)
- [Repository Structure](#repository-structure)
- [System Workflow](#system-workflow)
- [Hardware Configuration](#hardware-configuration)
- [Engineering Considerations](#engineering-considerations)
- [Applications](#applications)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)

## Problem Statement

Traditional irrigation practices often depend on manual
observation and fixed watering schedules.

Without continuous information about soil and environmental
conditions, farmers may encounter challenges such as:

- Excessive or insufficient irrigation.
- Inefficient water consumption.
- Uneven soil moisture across farmland.
- Limited visibility into changing environmental conditions.
- Delayed identification of areas requiring attention.
- Difficulty monitoring geographically distributed fields.

AGRIVEER explores an IoT-enabled approach to agricultural
monitoring by connecting field-level sensing devices with
digital monitoring interfaces.

## Project Objectives

- Monitor soil moisture using embedded sensor nodes.
- Enable wireless communication between distributed devices.
- Collect and visualize agricultural sensor readings.
- Identify farmland areas requiring attention.
- Integrate environmental and weather information.
- Support informed irrigation decisions.
- Explore scalable and energy-efficient agricultural IoT systems.
- Establish a foundation for predictive agricultural analytics.

## Key Features

### Hardware and Embedded Systems

- ESP32-based sensor data acquisition.
- Analog soil moisture measurement.
- Periodic sensor sampling.
- Wireless client-server communication.
- TCP-based sensor data transmission.
- Serial monitoring for debugging.

### Cloud and Data Visualization

- Firebase Realtime Database integration.
- Event-driven sensor data updates.
- Node-wise farmland visualization.
- Colour-coded moisture indicators.
- Percentage-based moisture display.
- Responsive agricultural monitoring dashboard.

### Weather Monitoring

- OpenWeather API integration.
- Temperature visualization.
- Humidity monitoring.
- Wind speed information.
- Weather condition indicators.

### Broader Prototype Design

- Distributed agricultural sensor networks.
- Long-range wireless communication.
- Battery-powered field monitoring.
- Solar-assisted power supply.
- Mobile-based agricultural monitoring.
- Cloud-based agricultural analytics.
- Predictive irrigation decision support.

The broader prototype features describe the project design
and are not all included in the current source repository.

## System Architecture

### Overall System Design

```mermaid
flowchart TD
    A[Agricultural Field] --> B[Sensor Nodes]

    B --> C[Soil Moisture Sensor]
    B --> D[Environmental Sensors]

    C --> E[ESP32 Microcontroller]
    D --> E

    F[Battery and Solar Power] -. Power .-> E

    E --> G[Wireless Communication]
    G --> H[Receiving Node or Gateway]

    H -. Proposed Cloud Integration .-> I[Cloud Data Management]

    I --> J[Firebase Realtime Database]
    I -.-> K[Predictive Analytics]

    J --> L[Agricultural Dashboard]
    M[Weather API] --> L

    K -.-> N[Irrigation Recommendations]
    L --> O[Farmer or System User]
    N -.-> O
```

The diagram represents the broader AGRIVEER system design.

The current repository contains the ESP32 Wi-Fi communication
prototype and Firebase-connected dashboard component. Complete
gateway-to-cloud integration, predictive analytics, and power
management implementations are not included.

### Available Firmware Architecture

```mermaid
flowchart LR
    A[Soil Moisture Sensor] --> B[ESP32 Client]
    B --> C[Analog Reading]
    C --> D[TCP Transmission]
    D --> E[Wi-Fi Network]
    E --> F[ESP32 Server]
    F --> G[Received Sensor Data]
    G --> H[Serial Monitor]
```

### Dashboard Architecture

```mermaid
flowchart TD
    A[Firebase Realtime Database] --> B[Realtime Listener]
    B --> C[React State Management]
    C --> D[Sensor Node Processing]
    D --> E[SVG Farmland Visualization]

    F[OpenWeather API] --> G[Weather Data Processing]
    G --> H[Weather Information Panel]

    E --> I[Agricultural Monitoring Dashboard]
    H --> I
```

## Hardware Components

The project explores a distributed agricultural sensing
architecture using the following hardware categories.

| Component | Purpose | Repository Status |
|---|---|---|
| ESP32 | Sensor processing and wireless communication | Firmware available |
| Soil moisture sensor | Soil condition measurement | Analog input implemented |
| Wi-Fi communication | Local wireless data transmission | Implemented |
| LoRa transceiver | Long-range field communication | Broader prototype design |
| Environmental sensors | Agricultural condition monitoring | Broader prototype design |
| Rechargeable battery | Portable field-node power supply | Broader prototype design |
| Solar charging module | Renewable power support | Broader prototype design |
| Gateway node | Collection of distributed sensor readings | Partial communication prototype |

Exact component models, circuit diagrams, power ratings,
and calibration details are not included in this repository.

## Technology Stack

| Layer | Technology |
|---|---|
| Microcontroller | ESP32 |
| Embedded Programming | Arduino C++ |
| Sensor Acquisition | Analog GPIO / ADC |
| Local Communication | Wi-Fi, TCP |
| Long-Range Communication Design | LoRa |
| Frontend | React |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Cloud Database | Firebase Realtime Database |
| Weather Integration | OpenWeather API |
| Data Visualization | SVG |
| UI Icons | Lucide React |
| Debugging | Arduino Serial Monitor |
| Version Control | Git, GitHub |

## Embedded System Implementation

The ESP32 firmware is organized into two logical components:
a sensor client and a receiving server.

### Sensor Client

The client is responsible for:

1. Initializing the soil moisture sensor input.
2. Connecting to a configured Wi-Fi network.
3. Reading analog soil moisture values.
4. Establishing a TCP connection with the server.
5. Transmitting sensor readings.
6. Closing the connection after transmission.
7. Repeating the sampling cycle.

### Receiving Server

The server is responsible for:

1. Connecting to a configured Wi-Fi network.
2. Starting a TCP server.
3. Listening for incoming client connections.
4. Receiving sensor readings.
5. Displaying received values through the serial monitor.
6. Closing completed client connections.

### Firmware Configuration

| Parameter | Value |
|---|---|
| Microcontroller | ESP32 |
| Sensor input | GPIO 34 |
| Sensor reading method | analogRead() |
| Communication protocol | TCP over Wi-Fi |
| Server port | 80 |
| Sampling delay | 2000 milliseconds |
| Serial baud rate | 115200 |

The available firmware contains separate client and server
programs within a single source file. These programs must
be separated before compiling and uploading them to their
respective ESP32 devices.

## Wireless Communication

### Wi-Fi Communication

The available firmware demonstrates local wireless
communication between ESP32 devices using TCP sockets.

The sensor client establishes a connection to a configured
server IP address and transmits the collected analog reading.

The server receives the transmitted data and displays it
through serial output.

Both devices require compatible network connectivity and
a reachable server address.

### LoRa Communication Design

The broader AGRIVEER hardware design explores LoRa-based
communication for agricultural environments where conventional
Wi-Fi coverage may be limited.

Potential benefits include:

- Long-range sensor communication.
- Reduced dependence on local Wi-Fi coverage.
- Distributed field monitoring.
- Support for low-power sensing devices.

The LoRa firmware is not included in the current repository.

## Cloud Data Management

The dashboard integrates Firebase Realtime Database to
retrieve and display agricultural sensor information.

A real-time database listener monitors the sensorData path
and updates the application when sensor readings change.

### Illustrative Database Structure

```json
{
  "sensorData": {
    "node_1": {
      "soilMoisture": 35
    },
    "node_2": {
      "soilMoisture": 62
    },
    "node_3": {
      "soilMoisture": 48
    }
  }
}
```

The values above are illustrative and do not represent
recorded experimental measurements.

### Data Processing Workflow

1. Receive a Firebase database snapshot.
2. Extract available sensor node records.
3. Map records into dashboard node objects.
4. Update React application state.
5. Refresh the farmland visualization.

The available ESP32 firmware does not directly upload
sensor readings to Firebase. The complete hardware-to-cloud
integration requires additional implementation or configuration.

## Monitoring Dashboard

The React dashboard provides a visual representation of
distributed agricultural sensor nodes.

### Farmland Visualization

- Individual sensor nodes displayed using SVG circles.
- Soil moisture values displayed as percentages.
- Node identifiers for visual differentiation.
- Colour-coded moisture conditions.
- Grid-based representation of agricultural monitoring points.
- Automatic interface updates when Firebase data changes.

### Moisture Indicators

The current dashboard uses a threshold-based colour
classification to highlight moisture conditions.

The threshold implementation and displayed legend require
alignment before the dashboard is used for irrigation decisions.

Actual irrigation thresholds should be calibrated according
to soil type, crop requirements, and sensor characteristics.

## Weather Integration

The dashboard includes an OpenWeather API integration
for retrieving environmental information.

### Weather Parameters

| Parameter | Purpose |
|---|---|
| Temperature | Environmental condition monitoring |
| Humidity | Atmospheric moisture information |
| Weather condition | General weather context |
| Wind speed | Environmental monitoring |

The weather integration requires a valid API key and
location configuration.

The repository currently contains a placeholder API key.

## Repository Structure

```text
Agriveer/
│
├── ESP32Wifi
│   └── ESP32 client and server firmware
│
├── component.tsk
│   └── React and TypeScript monitoring dashboard
│
└── README.md
    └── Project documentation
```

### Source Components

| File | Responsibility |
|---|---|
| ESP32Wifi | Sensor acquisition and Wi-Fi client-server communication |
| component.tsk | Firebase-connected farmland and weather dashboard |
| README.md | Architecture, implementation, and project documentation |

This repository preserves selected components of the
original hardware and software prototype rather than a
complete standalone deployment package.

## System Workflow

### Hardware Communication

1. Place the soil moisture sensor in the monitoring environment.
2. Initialize the ESP32 sensor client.
3. Connect the client and server to a reachable network.
4. Read analog soil moisture values.
5. Transmit readings to the receiving ESP32.
6. Display the received data through serial monitoring.

### Dashboard Monitoring

1. Connect the dashboard to Firebase Realtime Database.
2. Retrieve sensor records from the configured database path.
3. Convert records into visual monitoring nodes.
4. Display soil moisture values and condition indicators.
5. Retrieve weather information from the configured API.
6. Refresh the dashboard when sensor data changes.

### Intended Agricultural Decision Support

The broader system aims to combine sensor observations
and environmental information to help users identify
potential irrigation requirements.

## Hardware Configuration

### Development Requirements

- ESP32 development boards.
- Compatible soil moisture sensor.
- Arduino IDE.
- ESP32 board support package.
- USB programming cable.
- Suitable power supply.
- Accessible Wi-Fi network.

### Firmware Setup

1. Open the ESP32Wifi source file.
2. Separate the client and server programs.
3. Create individual Arduino sketches for each device.
4. Configure the Wi-Fi credentials locally.
5. Configure the server IP address in the client program.
6. Connect the sensor output to the configured analog input.
7. Compile and upload the server firmware.
8. Compile and upload the client firmware.
9. Use the serial monitor to observe communication.

Hardware connections and sensor voltage levels must be
verified against the actual component specifications.

### Dashboard Setup

The dashboard component requires:

- A configured React and TypeScript project.
- Firebase SDK.
- Firebase project configuration.
- Firebase Realtime Database.
- Tailwind CSS.
- Lucide React.
- A valid weather API configuration.

The complete frontend application and dependency manifest
are not included in this repository.

## Engineering Considerations

AGRIVEER explores practical challenges in hardware and
software system integration:

- Embedded sensor data acquisition.
- Analog-to-digital conversion.
- Network communication between distributed devices.
- TCP client-server architecture.
- Periodic data sampling.
- Cloud-based data synchronization.
- Event-driven frontend updates.
- Agricultural data visualization.
- External API integration.
- Energy-efficient field-node design.
- Sensor calibration and measurement consistency.
- Wireless network scalability.

## Applications

Potential applications of the AGRIVEER architecture include:

- Precision agriculture.
- Smart irrigation monitoring.
- Distributed farmland monitoring.
- Soil moisture management.
- Agricultural resource optimization.
- Environmental condition monitoring.
- Greenhouse monitoring.
- Remote agricultural decision support.

## Limitations

- The repository contains selected prototype components.
- Complete hardware-to-cloud integration is not included.
- The available firmware demonstrates Wi-Fi communication.
- LoRa implementation files are not available here.
- Sensor calibration parameters are not documented.
- Raw ADC readings require conversion before they can
  be interpreted as calibrated moisture percentages.
- The dashboard requires additional project configuration.
- Weather integration requires a valid API key.
- Predictive model implementation and evaluation results
  are not included.
- Large-scale field deployment and long-term performance
  have not been established by the available repository.

## Future Enhancements

- Complete end-to-end hardware-to-cloud integration.
- Expand long-range wireless communication using LoRa.
- Integrate additional agricultural sensors.
- Implement calibrated soil moisture measurements.
- Introduce configurable crop-specific thresholds.
- Improve battery and solar power management.
- Develop predictive irrigation recommendation models.
- Integrate historical sensor data analytics.
- Introduce automated irrigation control.
- Improve network reliability and fault handling.
- Implement secure device authentication.
- Develop mobile notification and alert systems.
- Conduct large-scale agricultural field evaluation.

## Sustainability and Social Impact

AGRIVEER explores how embedded systems and digital
agricultural technologies can contribute to:

- Responsible water resource management.
- Reduced dependence on manual field monitoring.
- Improved agricultural decision-making.
- Sustainable irrigation practices.
- Energy-efficient remote sensing.
- Accessible agricultural monitoring technology.

These represent the intended benefits of the project
rather than independently measured performance outcomes.

## Project Background

AGRIVEER was developed as an engineering prototype
exploring the integration of IoT, embedded systems,
wireless sensor networks, cloud technologies, and
agricultural monitoring.

The project demonstrates an interdisciplinary approach
to solving agricultural challenges through hardware
and software integration.

## Disclaimer

This project is intended for educational, research,
and prototype development purposes.

It is not a production-ready agricultural automation
or irrigation control system.
