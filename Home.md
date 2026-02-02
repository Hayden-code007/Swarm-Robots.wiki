# Cooperative Swarm Robots for Autonomous Object Transport

This project presents the design and implementation of a **vision-based swarm robotics system** capable of autonomous navigation and cooperative task execution. Multiple mobile robots coordinate with each other to move toward assigned destinations without centralized human intervention.

The system integrates **computer vision, wireless communication, and embedded control** to achieve scalable and reliable swarm behavior in indoor environments.

---

## Motivation

Modern industrial and warehouse environments demand scalable, flexible, and cost-effective automation solutions.  
This project explores how a swarm of simple, low-cost robots can collaboratively perform navigation and transport tasks using **vision-based localization** and **wireless communication**, instead of relying on expensive single-robot systems.

---

## Key Concepts

This project brings together multiple engineering domains:

- **Swarm Robotics** – Cooperative behavior using multiple robots  
- **Computer Vision** – Global tracking using ArUco markers  
- **Wireless Communication** – Low-latency ESP-NOW protocol  
- **Embedded Systems** – ESP8266-based robot control  
- **Autonomous Navigation** – Real-time decision making  

---

## System Overview

A global camera captures the workspace and identifies robots and destinations using **ArUco markers**. A Python-based controller processes the video feed, estimates robot positions and orientations, and computes navigation commands dynamically.

Each robot:
- Receives movement commands wirelessly  
- Detects obstacles locally using sensors  
- Adjusts motion to avoid collisions  
- Maintains safe distance from other robots  

This architecture enables coordinated and adaptive swarm behavior.

---

## Objectives

- Design a low-cost swarm robotics platform  
- Implement vision-based localization and navigation  
- Enable autonomous multi-robot coordination  
- Demonstrate obstacle avoidance and task sequencing  
- Validate system performance in indoor environments  

---

## Applications

The proposed system can be extended to:

- Industrial automation  
- Warehouse logistics  
- Surveillance and monitoring  
- Multi-agent robotics research  
- Educational robotics platforms  

---

## Wiki Navigation

- **System Architecture** → Overall design and data flow  
- **Vision-Based Localization** → Marker detection and navigation logic  
- **Navigation & Obstacle Avoidance** → Robot behavior and control strategy  
- **Setup & Execution** → Running and testing the system  

---

### Note

This Wiki provides a detailed explanation of the system design and working principles.  
For a quick overview and source code, refer to the **README** and repository files.
