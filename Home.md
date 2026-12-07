# Welcome to the GazeFollower Wiki

**GazeFollower** is an open-source, lightweight, and Pythonic deep learning-based gaze tracking system designed for standard web cameras. It provides real-time gaze estimation, flexible calibration, event triggers, and seamless integration with **PyGame** and **PsychoPy** for psychology, HCI, and usability research.

## Core Pipeline

```text
WebCamCamera
   │  RGB/BGR Frame
   ▼
MediaPipeFaceAlignment  ──►  Face & Left/Right Eye Patch Extraction (478 landmarks)
   │  FaceInfo (face_rect, left_rect, right_rect, eye openness)
   ▼
MGazeNetGazeEstimator   ──►  MNN Deep Learning Inference (base.mnn)
   │  Raw Gaze Coordinates & Features
   ▼
SVRCalibration          ──►  Support Vector Regression (RBF-kernel SVR for X & Y)
   │  Calibrated Screen Coordinates
   ▼
HeuristicFilter / OneEuroFilter
   │
   ▼
GazeInfo (timestamp, raw / calibrated / filtered coordinates, openness, trigger)
```

## Key Features

- **MediaPipe Face & Eye Patch Alignment**: Uses MediaPipe FaceLandmarker / FaceMesh as the default alignment backend to accurately crop face and bilateral eye patches and compute eye openness.
- **SVR Calibration (Default)**: Built-in RBF-kernel Support Vector Regression (`SVRCalibration`) for accurate gaze-to-screen mapping with automatic model persistence.
- **Multiple Calibration Paradigms**: Supports 5-point, 9-point, 13-point (default), and Lissajous smooth-pursuit calibration, as well as point-and-click mode.
- **Multiprocessing Isolation**: Runs camera capture and ML inference in a dedicated child process by default (`use_multiprocessing=True`), preventing Python GIL contention and frame drops in PsychoPy / PyGame experiments.
- **Experiment Ready**: Supports real-time triggers (`send_trigger`), subscriber callbacks (`add_subscriber`), and CSV data export (`save_data`).

## Wiki Contents

1. [[Installation & Quick Start|Installation-and-Quick-Start]] — Environment setup, installation, minimal example, and PsychoPy / PyGame templates.
2. [[Configuration & Calibration|Configuration-and-Calibration]] — `DefaultConfig` options, SVR calibration, calibration patterns, and Lissajous latency tuning.
3. [[Architecture & Components|Architecture-and-Components]] — Internal pipeline details, multiprocessing mode, and how to write custom components.
4. [[API Reference|API-Reference]] — Complete reference for core classes and data structures.
5. [[Changelog & FAQ|Changelog-and-FAQ]] — Version history, troubleshooting tips, and requesting the 32M base model.

## Citation

If you use GazeFollower in your research, please cite:

```bibtex
@article{zhu2025gazefollower,
  title={GazeFollower: An open-source system for deep learning-based gaze tracking with web cameras},
  author={Zhu, Gancheng and Duan, Xiaoting and Huang, Zehao and Wang, Rong and Zhang, Shuai and Wang, Zhiguo},
  journal={Proceedings of the ACM on Computer Graphics and Interactive Techniques},
  volume={8},
  number={2},
  pages={1--18},
  year={2025},
  publisher={ACM New York, NY}
}
```
