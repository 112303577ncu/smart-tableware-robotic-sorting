# Project Overview

## Background

Random object picking and arrangement is a common challenge in robotics, automation, logistics, and smart manufacturing. The task requires a robot to recognize objects, estimate their poses, transform image coordinates into robot coordinates, and execute reliable pick-and-place actions.

This project focuses on tableware sorting because spoons, forks, and knives are visually similar, elongated, and direction-sensitive. Their 180-degree orientation ambiguity makes them suitable for studying practical robot vision problems.

## Hardware and Software

- 6-axis robotic arm
- Suction end-effector
- Intel RealSense camera
- ArUco markers for calibration
- Python
- OpenCV
- Ultralytics YOLOv11n-seg

## Main Problems Solved

1. **Perspective distortion**
   - Solved by detecting four ArUco marker centers and applying `cv2.getPerspectiveTransform` and `cv2.warpPerspective`.

2. **Object direction ambiguity**
   - Solved by combining PCA with contour width comparison.

3. **End-effector offset**
   - Solved with TCP eccentricity compensation.

4. **Plate detection interference**
   - Reduced by separating tableware detection and plate detection into two models.

## Competition Result Summary

The system successfully completed most detection, pickup, orientation, and sorting tasks. The remaining errors were mainly caused by narrow knife suction instability and occasional wrong direction estimation for fork placement.
