# Setup and Execution

This page describes the hardware setup, software requirements, and execution steps required to run the swarm robotics system successfully.

---

## Hardware Requirements

- ESP8266-based mobile robots
- DC motors with motor driver
- Obstacle detection sensors
- Printed ArUco markers (DICT_6X6_250)
- Mobile phone or IP camera
- Stable Wi-Fi network
- Indoor testing environment

---

## Robot Setup

Each robot must be:
- Flashed with ESP8266 firmware supporting:
  - ESP-NOW communication
  - HTTP endpoints for movement commands
- Assigned a unique ArUco marker ID
- Configured with a unique IP address

Ensure motors and sensors are properly calibrated before testing.

---

## Software Requirements

- Python 3.8 or above
- OpenCV (with ArUco module)
- NumPy
- Requests library

Install required dependencies using:
        ```bash
        pip install opencv-contrib-python numpy requests

## Controller Configuration

### Before running the controller script:

-Update the IP camera stream URL

-Set correct robot IP addresses

-Assign destination and start marker IDs

-Adjust navigation and safety parameters if required

### All configurations are defined in the main Python controller file.

##Running the System

-Power ON all robots and ensure network connectivity

-Start the IP camera stream

-Place ArUco markers within the camera field of view

-Run the Python controller script

-python SWARMROBOTBRAIN.py


## Observe real-time robot tracking and movement

Press q to safely stop execution
