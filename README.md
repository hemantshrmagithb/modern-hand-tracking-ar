<div align="center">

# Modern Hand Tracking AR

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-00A67E?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/edge/mediapipe/solutions/guide)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**Real-time hand tracking with an animated, futuristic AR interface.**

[Demo](#-demo) · [Features](#-features) · [Getting Started](#-getting-started) · [Gestures](#-gesture-modes) · [Controls](#-controls)

</div>

---

## Overview

**Modern Hand Tracking AR** uses MediaPipe hand landmarks and OpenCV to turn a live webcam feed into an interactive augmented-reality experience. It recognizes open hand, pinch, and fist states, then renders neon HUDs, particles, glow effects, and gesture metrics around the detected palm.

## Demo

<p align="center">
  <img src="Hand%20Gestures.gif" alt="Modern Hand Tracking AR demo" width="850">
</p>

## Features

- **Real-time hand landmark detection** with a single-hand MediaPipe Tasks pipeline
- **Open hand mode** with rotating hexagons, particle rings, fingertip connectors, and angle display
- **Pinch mode** with pulsing neon effects and a live percentage indicator
- **Fist mode** with counter-rotating hexagons and locked-state feedback
- **Live HUD status panel** showing gesture name, FPS, and timestamp
- **Low-latency webcam mirroring** for natural left/right interaction
- **Two script options**: modern Tasks API and a compatibility shim

## Gesture Modes

| Gesture | Detection | Visual Output |
| :---: | :--- | :--- |
| **Open Hand** | Fingertips remain at a large distance from the palm | Full neon AR interface, angle meter, and particle effects |
| **Pinch** | Thumb and index finger move close together | Pulse rings and dynamic pinch percentage |
| **Fist** | Fingertips remain close to the palm | Rotating hexagonal lock visualization |
| **No Hand** | No hand detected in the frame | Status panel reports `NO HAND` |

## Tech Stack

- **Python 3.11+** — application runtime
- **OpenCV** — webcam capture and real-time rendering
- **MediaPipe** — hand landmark detection
- **NumPy** — geometry and image calculations

## Getting Started

### Prerequisites

- Python 3.11 or newer
- A working webcam
- Internet access for the initial package installation

### 1. Clone the repository

```bash
git clone https://github.com/hemantshrmagithb/modern-hand-tracking-ar.git
cd modern-hand-tracking-ar
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirement.txt
```

The repository includes `hand_landmarker.task`, so no separate model download is required.

### 4. Run the application

```bash
python modern_hand_tracking_ar.py
```

For environments using the MediaPipe compatibility shim:

```bash
python modern_hand_tracking_ar_shim.py
```

> **macOS/Linux camera permissions:** allow Terminal or your IDE to access the webcam when prompted.

## Controls

| Key | Action |
| :---: | :--- |
| `ESC` | Exit the application |

## Project Structure

```text
modern-hand-tracking-ar/
├── modern_hand_tracking_ar.py       # MediaPipe Tasks implementation
├── modern_hand_tracking_ar_shim.py  # Compatibility shim
├── hand_landmarker.task             # MediaPipe hand model
├── requirement.txt                  # Python dependencies
├── Hand Gestures.gif                # Project demo
├── LICENSE                          # MIT license
└── README.md
```

## How It Works

1. OpenCV captures and mirrors the webcam frame.
2. MediaPipe detects 21 hand landmarks and their connections.
3. The application calculates palm position, fingertip distances, and thumb-index pinch distance.
4. Gesture thresholds select the open hand, pinch, fist, or no-hand state.
5. OpenCV draws the live HUD, animations, and status information over the camera feed.

## Troubleshooting

| Problem | Suggested fix |
| :--- | :--- |
| `ModuleNotFoundError` | Activate the virtual environment and run `pip install -r requirement.txt` |
| Camera does not open | Close applications using the webcam and verify OS camera permissions |
| Model cannot be loaded | Confirm `hand_landmarker.task` is present in the project root |
| Low frame rate | Improve lighting, reduce system load, or lower camera resolution |

## Contributing

Contributions are welcome. Please open an issue to discuss a new feature or bug fix, then submit a pull request with focused, tested changes.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

## License

Distributed under the [MIT License](LICENSE).

<div align="center">

Made with Python, OpenCV, and MediaPipe

</div>
