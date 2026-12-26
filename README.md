# Vehicle Detection & Red-Light Violation Monitoring (YOLOv8)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8-00FFFF)](https://github.com/ultralytics/ultralytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Automated traffic surveillance system built with **Ultralytics YOLOv8** and **OpenCV** that tracks vehicles across intersections, detects red-light signal violations, and archives annotated violation frames and video.

## Key Features
- **Multi-Vehicle Tracking**: Tracks vehicles continuously across traffic frames using YOLOv8 nano weights.
- **Red-Light Violation Logic**: Flags vehicles crossing the stop-line boundary during active red-signal phases and saves timestamped violation evidence.

![Sample Detection](./Screenshot.png)

## Project Structure
```
Vehicle-Detection-Project/
├── main.py                         # YOLOv8 vehicle tracking & red-light violation detector
├── Vehicle_Detection_Training.ipynb # Custom training notebook
├── yolov8n.pt                      # Pretrained YOLOv8 weights
├── Traffic_Video.mp4               # Input traffic footage
├── Annotated_Video.mp4             # Rendered output video
└── violations/                     # Captured violation frames
```

## Tech Stack
Python · Ultralytics YOLOv8 · OpenCV · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Vehicle-Detection-Project.git
cd Vehicle-Detection-Project
pip install ultralytics opencv-python numpy
python main.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
