# Technical Report Summary

## 1. Calibration

The system detects ArUco markers around the workspace and converts the camera image into a top-down corrected view. This helps reduce perspective distortion and improves the mapping between image pixels and physical coordinates.

## 2. Object Detection

The system uses a YOLOv11n-seg model to detect and segment tableware. Instance segmentation is preferred over bounding-box detection because the object contour is needed for orientation analysis.

## 3. Orientation Estimation

PCA is applied to contour points to compute the main axis and secondary axis of each object. Since PCA alone cannot distinguish front/back direction, the contour is split along the main axis. The width distribution of both ends is compared to determine the head and handle direction.

## 4. TCP Compensation

The suction cup has a fixed offset from the robot's sixth-axis rotation center. When the end-effector rotates, the suction center moves along a circular path. The compensation model computes the displacement between the current and target angles and subtracts it from the target coordinate.

Formula:

```text
Delta_x = R * (cos(theta_target) - cos(theta_current))
Delta_y = R * (sin(theta_target) - sin(theta_current))
X_corrected = X_target - Delta_x
Y_corrected = Y_target - Delta_y
```

## 5. Dynamic Plating Logic

For the advanced stage, the system scans plates first, classifies them into left and right targets according to geometry, and then places detected tableware with category-specific offsets.

## 6. Future Work

- Add RGB-D point cloud processing.
- Add visual servoing for closed-loop correction.
- Improve end-effector design for knives and thin objects.
- Replace fixed heuristics with state-machine or reinforcement-learning based decision logic.
