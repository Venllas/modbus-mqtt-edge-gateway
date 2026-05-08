# Industrial IoT Edge Gateway: Modbus-to-MQTT Bridge

## Overview
This project implements an Industrial Internet of Things (IIoT) gateway designed to bridge legacy industrial protocols with modern cloud-native messaging. Specifically, it provides a bidirectional communication path between Modbus TCP/RTU controllers and MQTT-based messaging brokers, enabling real-time telemetry from industrial actuators and sensors.

## Engineering Architecture

### 1. Modbus Process Simulation (`modbus_slave.py`)
- **Virtual PLC Engine**: A Python-based Modbus TCP server that simulates industrial process variables.
- **Register Management**: Implements holding register logic for real-time data emulation (e.g., fluid levels, thermal sensors) with automated state cycling.

### 2. Edge Telemetry Gateway (`modbus_to_mqtt.py`)
- **Protocol Ingress**: Reads 16-bit register data from Modbus TCP endpoints using highly efficient polling mechanisms.
- **Message Serialization**: Transforms raw industrial data into structured JSON payloads for cloud ingestion.
- **MQTT Egress**: Implements the Paho-MQTT client for high-reliability message delivery to enterprise brokers.

### 3. Data Visualization & HMI
- **Real-Time Instrumentation**: Integration hooks for Node-RED or similar SCADA-lite dashboards.
- **Trend Analysis**: Capability for gauge and time-series chart visualization of industrial telemetry.

## System Components

| Module | Technical Function |
|------|-------------|
| `modbus_slave.py` | Modbus TCP Server / Process Simulator |
| `modbus_to_mqtt.py` | Edge Gateway / MQTT Publisher |

## Hardware & Environment
- **Target Platform**: Raspberry Pi (Optimized for Pi Zero)
- **Communications**: Ethernet/Wi-Fi (Modbus TCP), MQTT (Broker-mediated)
- **Logic Stack**: Python 3.x, Pymodbus, Paho-MQTT

## Deployment Configuration
- **Network Protocol**: Modbus over TCP/IP
- **Messaging Protocol**: MQTT 3.1.1/5.0
- **Serialization Format**: JSON

## License
Distributed under the MIT License.
