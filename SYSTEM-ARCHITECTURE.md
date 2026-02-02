# System Architecture

This page describes the overall architecture of the **Cooperative Swarm Robots for Autonomous Object Transport** system. The design follows a modular approach, separating vision processing, decision making, and robot execution to achieve scalability and reliability.

---

## Architectural Overview

The system is composed of two main layers:

1. **Central Vision-Based Controller**
2. **Swarm Robot Units**

A global camera provides visual feedback, while robots execute commands locally based on wireless communication.

---

## Central Vision-Based Controller

The central controller is implemented in **Python** and acts as the decision-making unit of the system.

### Responsibilities
- Capture live video stream from an IP camera
- Detect ArUco markers representing robots and destinations
- Estimate robot position and orientation
- Compute distance and angular deviation to targets
- Decide navigation commands in real time
- Transmit movement commands to robots via HTTP

### Key Technologies
- OpenCV (ArUco marker detection)
- NumPy (vector and geometry calculations)
- Python multithreading (real-time processing)

The controller does not directly move robots; instead, it computes high-level movement decisions and sends them wirelessly.

---

## Swarm Robot Units

Each robot in the swarm is a self-contained mobile unit built around an **ESP8266 microcontroller**.

### Robot Components
- ESP8266 microcontroller
- DC motors with motor driver
- Obstacle detection sensors
- Wireless communication module
- Unique ArUco marker for identification

### Robot Responsibilities
- Receive navigation commands from the controller
- Execute movement commands (forward, left, right, stop, reverse)
- Detect obstacles using onboard sensors
- Report sensor status back to the controller
- Maintain safe distance from other robots

Each robot operates independently but follows the coordination logic provided by the controller.

---

## Communication Architecture

### Vision Communication
- The IP camera streams live video to the Python controller.
- All vision processing is centralized to reduce hardware cost on robots.

### Robot Communication
- **ESP-NOW** protocol is used for low-latency peer-to-peer communication.
- HTTP requests are used to send movement commands.
- Robots periodically send sensor and status updates.

This hybrid communication approach ensures reliable control and real-time responsiveness.

---

## Data Flow

The overall data flow in the system follows this sequence:

1. Camera captures the environment
2. Controller detects ArUco markers
3. Robot positions and orientations are calculated
4. Navigation and obstacle avoidance logic is applied
5. Movement commands are sent to robots
6. Robots execute commands and report status
7. Controller updates decisions continuously

This loop runs in real time, enabling smooth and adaptive swarm behavior.

---

## Scalability and Modularity

The architecture is designed to be scalable:

- Additional robots can be added by assigning new ArUco markers
- The controller logic supports multiple robots simultaneously
- Robot hardware remains simple and low-cost
- System behavior can be modified through software changes only

This modular design allows the system to adapt to different environments and applications.

---

## Summary

The proposed architecture combines:
- Centralized vision-based intelligence
- Decentralized robot execution
- Wireless low-latency communication

This balance enables efficient swarm coordination while keeping individual robot complexity minimal.
