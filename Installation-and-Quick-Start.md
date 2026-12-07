# Installation & Quick Start

## Requirements

- **Python**: 3.9 – 3.13
- **OS**: Windows, macOS, Linux
- **Hardware**: Any standard USB or built-in webcam
- **Core Dependencies**: `mediapipe`, `MNN`, `numpy`, `opencv-python`, `pandas`, `pygame`, `screeninfo`

## Installation

### From PyPI (Recommended)

```bash
python -m pip install gazefollower
```

### From Source

```bash
git clone https://github.com/GanchengZhu/GazeFollower.git
cd GazeFollower
python -m pip install -e .
```

## Minimal Quick Start (PyGame)

```python
import pygame
from gazefollower import GazeFollower

if __name__ == "__main__":
    gf = GazeFollower()

    # 1. Preview camera and verify face/eye alignment
    gf.preview()

    # 2. Run calibration (default: 13-point SVR calibration)
    gf.calibrate()

    # 3. Start eye-tracking data recording
    gf.start_sampling()
    gf.send_trigger(10)
    pygame.time.wait(5000)
    gf.stop_sampling()

    # 4. Save recorded gaze data and release resources
    gf.save_data("demo.csv")
    gf.release()
```

> **Note for Windows / macOS**: Because `GazeFollower` uses multiprocessing (`spawn`) by default, always place your entry script inside `if __name__ == "__main__":`.

## Using with PsychoPy

Pass an existing PsychoPy `visual.Window` directly to `preview(win=win)` and `calibrate(win=win)`. Because GazeFollower runs ML inference in a separate child process by default, PsychoPy stimulus rendering (`win.flip()`) remains smooth.

```python
from psychopy import visual, core, event
from gazefollower import GazeFollower

if __name__ == "__main__":
    win = visual.Window(fullscr=True, units="pix", color=[128, 128, 128], colorSpace="rgb255")

    gf = GazeFollower()
    gf.preview(win=win)
    gf.calibrate(win=win)
    gf.start_sampling()

    gf.send_trigger(202)
    t_start = core.getTime()
    while core.getTime() - t_start < 10.0:
        if event.getKeys(["escape", "space"]):
            break
        gaze_info = gf.get_gaze_info()
        if gaze_info and gaze_info.status:
            gx, gy = gaze_info.filtered_gaze_coordinates
            # Convert top-left pixel coordinates to PsychoPy center-origin coordinates
            px = gx - win.size[0] // 2
            py = (win.size[1] // 2) - gy
        win.flip()

    gf.stop_sampling()
    gf.save_data("psychopy_demo.csv")
    gf.release()
    win.close()
    core.quit()
```

## Recorded CSV Data Format

`gf.save_data("output.csv")` writes comma-separated rows containing:

| Column | Description |
| --- | --- |
| `timestamp` | Frame capture timestamp |
| `raw_x`, `raw_y` | Raw gaze prediction from `MGazeNetGazeEstimator` |
| `calibrated_x`, `calibrated_y` | Screen coordinates after `SVRCalibration` (in pixels) |
| `filtered_x`, `filtered_y` | Smoothed screen coordinates after gaze filtering (in pixels) |
| `left_openness`, `right_openness` | Left and right eye polygon area openness metrics |
| `tracking_state` | Tracking state enum value (`TrackingState`) |
| `status` | `1` if valid gaze sample, `0` otherwise |
| `event` | Eye movement event enum value (`EyeMovementEvent`) |
| `trigger` | Event trigger code sent via `send_trigger()` (`0` when no trigger) |
