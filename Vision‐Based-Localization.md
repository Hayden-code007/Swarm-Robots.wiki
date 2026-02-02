# Vision-Based Localization

Vision-based localization is a core component of the swarm robotics system. Instead of relying on onboard localization sensors such as GPS or LIDAR, the system uses a **global camera** and **ArUco markers** to accurately identify the position and orientation of each robot in real time.

This approach reduces hardware complexity on individual robots while providing reliable localization within an indoor environment.

---

## ArUco Marker Identification

Each robot and destination point is assigned a **unique ArUco marker** from the predefined dictionary `DICT_6X6_250`.

The camera continuously captures video frames, and the controller detects these markers using OpenCV. Only the markers relevant to robots and destinations are processed, ensuring efficient computation.

Each detected marker provides:
- Marker ID
- Corner coordinates
- Bounding box
- Center position

---

## Position Estimation

The 2D position of a robot is computed by averaging the four detected corner points of its ArUco marker.

This center point represents the robot’s location in the camera frame and is used for:
- Distance calculation
- Collision avoidance
- Navigation control

The global coordinate system remains consistent as long as the camera position is fixed.

---

## Orientation Estimation

The orientation of the robot is estimated using the **front edge of the ArUco marker**.

A forward direction vector is computed by:
- Identifying the midpoint of the front marker edge
- Forming a vector from the marker center to this midpoint

This vector represents the direction in which the robot is currently facing and is essential for navigation decisions.

---

## Target Direction Vector

To guide the robot toward its destination, a target vector is computed from:
- Robot position
- Destination marker position

This vector indicates the direction the robot must move to reach its target.

---

## Angle Calculation

The following diagram illustrates the vision-based navigation pipeline used to convert visual information into movement commands.
![alt]("")

The angular difference between the robot’s forward direction and the target direction is computed using vector geometry.

- **Dot product** is used to calculate the magnitude of the angle
- **Cross product** determines whether the robot must turn left or right

Based on this angle:
- Small angle → move forward
- Large angle → turn left or right

This ensures smooth and accurate alignment with the destination.

---

## Robustness and Reliability

To handle temporary loss of markers:
- Last known marker positions are retained for a short duration
- Marker disappearance is tracked using frame counters
- Navigation resumes smoothly once markers reappear

This improves stability under varying lighting and partial occlusion.

---

## Advantages of Vision-Based Localization

- Eliminates need for expensive localization hardware
- Provides accurate global positioning
- Simplifies robot hardware design
- Scales easily with additional robots
- Ideal for indoor testing environments

---

## Summary

Vision-based localization enables precise tracking and navigation of multiple robots using a single camera. By combining ArUco marker detection with geometric computations, the system achieves reliable positioning and orientation estimation, forming the foundation for coordinated swarm behavior.
