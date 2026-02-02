# Navigation and Obstacle Avoidance

This page explains how robots in the swarm navigate toward their destinations while safely avoiding obstacles and maintaining coordinated behavior. Navigation decisions are computed centrally, while obstacle detection is handled locally on each robot.

---

## Navigation Strategy

Each robot follows a goal-oriented navigation strategy based on its assigned destination. The controller continuously evaluates the robot’s position and orientation relative to the target and issues appropriate movement commands.

Navigation decisions are recalculated in real time, allowing robots to adapt to environmental changes and swarm interactions.

---

## Distance-Based Navigation

The distance between a robot and its destination is calculated using the 2D positions obtained from vision-based localization.

- If the distance is greater than a predefined threshold, the robot continues navigating.
- If the robot enters the destination zone, it is considered to have reached the target.

Upon reaching a destination, the robot:
- Stops movement
- Waits for a fixed duration
- Proceeds to the next assigned task or destination

---

## Direction Control Logic

To align the robot with its destination, two vectors are considered:
- **Forward vector** – direction the robot is currently facing
- **Target vector** – direction from robot to destination

The angle between these vectors determines the robot’s action:

- Small angle → Move forward
- Large angle → Turn left or right

The turn direction is decided using the sign of the cross product, ensuring correct orientation adjustment.

This vector-based approach provides smooth and stable navigation.

---

## Obstacle Detection

Each robot is equipped with onboard sensors to detect obstacles in three directions:
- Front
- Left
- Right

When an obstacle is detected, the robot immediately reports its status to the controller, including the direction of detection.

Obstacle handling is prioritized over navigation to ensure safety.

---

## Obstacle Avoidance Behavior

Upon detecting an obstacle, the robot switches from navigation mode to **AVOIDING mode**.

The avoidance sequence consists of:
1. Reversing for a short duration
2. Turning away from the detected obstacle
3. Resuming normal navigation

This behavior prevents collisions while maintaining overall swarm coordination.

---

## Inter-Robot Collision Avoidance

To avoid collisions between robots:
- A safety radius is maintained around each robot
- If another robot enters this radius, movement is temporarily stopped
- Navigation resumes once a safe distance is restored

This ensures smooth multi-robot operation without physical interference.

---

## Robot State Machine

Each robot operates using a finite state machine to manage behavior transitions.

### States
- **IDLE** – Waiting for task initiation  
- **NAVIGATING** – Moving toward a destination  
- **WAITING_AT_DESTINATION** – Paused after reaching a target  
- **AVOIDING** – Executing obstacle avoidance  
- **RETURNING_HOME** – Navigating back to start position  
- **TASK_COMPLETE** – Task execution finished  

State transitions ensure predictable, structured, and safe robot behavior.

---

## Robustness Features

- Continuous re-evaluation of navigation commands
- Temporary memory of last known positions
- Priority-based handling of obstacles
- Safe stopping during uncertain conditions

These features improve system stability during real-world operation.

---

## Summary

The navigation and obstacle avoidance strategy combines global vision-based intelligence with local sensor feedback. By integrating vector-based navigation, obstacle detection, and a structured state machine, the system achieves reliable, safe, and coordinated swarm movement.
