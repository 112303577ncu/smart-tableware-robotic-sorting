# Smart Tableware Robotic Sorting System

This repository documents a student robotics and computer vision project for automatic tableware detection, orientation estimation, suction-based pickup, and dynamic sorting with a 6-axis robotic arm.

The project integrates:

- **YOLOv11n-seg instance segmentation** for tableware recognition
- **Intel RealSense RGB image capture**
- **ArUco marker based perspective calibration**
- **PCA-based orientation estimation** with a contour-width comparison method
- **TCP eccentricity compensation** for suction cup offset correction
- **Dual-model detection workflow** for tableware and plate detection
- **Rule-based dynamic placement logic** for spoon / fork / knife arrangement

> This repository is being organized as an open-source educational reference for students and developers learning robot vision integration, calibration, and manipulation workflows.

## Project Goal

The goal is to build a robotic system that can detect randomly placed tableware, estimate each item's orientation, pick it up using a suction end-effector, and place it into the correct target area or plate with the required direction.

The project contains two task stages:

1. **Basic sorting task**: detect randomly placed spoons, forks, and knives, then sort them into fixed boxes with a consistent orientation.
2. **Advanced dynamic plating task**: detect plates, accept a user-defined target color/category rule, and place tableware on plates in a fixed order.

## System Architecture

```text
RGB Image Capture
        |
        v
ArUco Marker Detection + Perspective Transform
        |
        v
YOLOv11n-seg Instance Segmentation
        |
        v
Object Center + Mask Extraction
        |
        v
PCA Orientation Estimation
        |
        v
Width-Based Head/Tail Direction Correction
        |
        v
Robot Coordinate Conversion
        |
        v
TCP Eccentricity Compensation
        |
        v
Robotic Arm Pick-and-Place Control
```

## Key Technical Ideas

### 1. Instance Segmentation for Tableware Detection

Instead of only using bounding boxes, the system uses segmentation masks to obtain object contours. This is important because tableware objects are long, thin, and direction-sensitive.

### 2. PCA + Width Comparison for Orientation

PCA gives the main axis of each object, but it cannot distinguish between 0 degrees and 180 degrees. To solve this, the contour is projected along the main and secondary axes. The system compares the width distribution of both ends to infer the head and handle direction.

### 3. TCP Eccentricity Compensation

Because the suction cup center and the sixth-axis rotation center are not aligned, rotating the end-effector introduces an XY displacement. The system compensates for this offset using trigonometric geometry.

### 4. Dual-Model Detection Strategy

For the advanced task, one YOLO model detects tableware and another detects plates. This reduces false detection caused by plate edges, reflections, or background patterns.

## Repository Structure

```text
.
├── README.md
├── README_zh-TW.md
├── docs/
│   ├── project_overview.md
│   ├── technical_report_summary.md
│   └── application_other_info.md
├── src/
│   ├── README.md
│   └── placeholder_pipeline.py
├── assets/
│   └── README.md
├── models/
│   └── README.md
├── data/
│   └── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Current Status

This repository is an initial public documentation scaffold. The implementation code, sanitized examples, and demonstration materials can be added gradually after removing private information, course-only materials, and model/data files that cannot be redistributed.

## Suggested Future Improvements

- Add sanitized Python modules for calibration, detection, orientation estimation, and robot control.
- Add example images and annotated outputs.
- Add a short demo video link.
- Add a reproducible setup guide.
- Add closed-loop visual feedback for post-pick and post-place correction.
- Add RGB-D point cloud integration for stacked object handling.

## License

This repository uses the MIT License unless otherwise specified.
