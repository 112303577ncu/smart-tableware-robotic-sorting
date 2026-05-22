# Source Code Folder

This folder is reserved for sanitized project code.

Suggested modules to add:

```text
src/
├── calibration.py              # ArUco detection and perspective transform
├── detection.py                # YOLO inference wrapper
├── orientation.py              # PCA + width comparison orientation estimation
├── tcp_compensation.py         # TCP eccentricity compensation
├── robot_control.py            # Robot motion command wrapper
├── dynamic_plating.py          # Plate scanning and placement rules
└── main.py                     # Example pipeline
```

Before uploading code publicly, remove:

- private IP addresses
- local file paths
- school-only credentials or tokens
- private model weights
- private dataset paths
- personal information
