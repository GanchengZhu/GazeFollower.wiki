# Configuration & Calibration

## DefaultConfig Overview

All runtime and calibration settings are managed through `gazefollower.misc.DefaultConfig`:

```python
from gazefollower import GazeFollower
from gazefollower.misc import DefaultConfig, CalibrationMode

config = DefaultConfig()
config.cali_mode = CalibrationMode.NINE_POINT  # or 5, 9, 13, 0 ('lissajous')
config.cali_click_mode = False
config.use_multiprocessing = True

gf = GazeFollower(config=config)
```

### Key Configuration Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `cali_mode` | `13` (`CalibrationMode.THIRTEEN_POINT`) | Calibration pattern: `5`, `9`, `13`, or `0` / `'lissajous'` |
| `cali_click_mode` | `False` | If `True`, enables point-and-click calibration (user clicks each target dot) |
| `eye_blink_threshold` | `10` | Frame count threshold for blink filtering during calibration |
| `lissajous_frame_latency` | `4` | Camera & pipeline frame latency compensation for Lissajous mode |
| `lissajous_duration` | `24.0` | Total duration (seconds) of Lissajous smooth-pursuit trajectory |
| `lissajous_freq_x` | `1.0 / 12.0` | Horizontal oscillation frequency (Hz) for Lissajous curve |
| `lissajous_freq_y` | `1.0 / 8.0` | Vertical oscillation frequency (Hz) for Lissajous curve |
| `use_multiprocessing` | `True` | Runs ML inference in a dedicated worker process |
| `enable_face_filter` | `False` | Enables 1-Euro smoothing on face/eye bounding boxes and landmarks |
| `filter_min_cutoff` | `1.0` | Minimum cutoff frequency for the 1-Euro face filter |
| `filter_beta` | `0.01` | Speed coefficient for the 1-Euro face filter |
| `screen_size` | Auto-detected (fallback `[1920, 1080]`) | Screen resolution `[width, height]` in pixels |
| `screen_physical_size` | `None` | Optional physical screen size `(width_cm, height_cm)` for cm-space calibration |
| `camera_position` | `(17.15, -0.68)` | Physical camera offset `(x, y)` in cm (used when `screen_physical_size` is set) |

---

## Default Calibration Model: `SVRCalibration`

GazeFollower uses **Support Vector Regression** (`SVRCalibration`, powered by OpenCV `cv2.ml.SVM`) as its default calibration algorithm.

- Trains two independent `EPS_SVR` models with an `RBF` kernel (`C=1.0`, `gamma=0.005`, `p=0.001`) for X and Y gaze coordinates.
- Automatically persists trained models to `~/GazeFollower/calibration/svr_x.xml` and `svr_y.xml` (or a custom directory passed via `SVRCalibration(model_save_path=...)`).
- In multiprocessing mode, fitted SVR models are automatically synchronized from the main process to the inference worker process after `calibrate()`.

```python
from gazefollower import GazeFollower
from gazefollower.calibration import SVRCalibration

calib = SVRCalibration(model_save_path="./my_calibration_models")
gf = GazeFollower(calibration=calib)
```

---

## Calibration Patterns

### 1. N-Point Fixation Calibration (`5`, `9`, `13`)
- **5-Point (`CalibrationMode.FIVE_POINT`)**: Fast calibration (center + 4 corners).
- **9-Point (`CalibrationMode.NINE_POINT`)**: Balanced 3×3 grid.
- **13-Point (`CalibrationMode.THIRTEEN_POINT`, Default)**: High-precision coverage across screen center, edges, and mid-quadrants.

By default (`cali_click_mode = False`), each target dot waits briefly for fixation and automatically collects 45 frames of gaze features.

### 2. Point-and-Click Calibration (`cali_click_mode = True`)
When enabled for 5-, 9-, or 13-point modes, the participant looks at each dot and clicks it with the mouse. GazeFollower buffers the pre-click gaze features (last 10 frames) to commit the calibration point and immediately advances to the next target.

### 3. Lissajous Smooth Pursuit (`CalibrationMode.LISSAJOUS` / `0`)
A continuous moving dot follows a Lissajous trajectory across the screen for `lissajous_duration` seconds while collecting dense gaze samples.
- `lissajous_frame_latency` (default: `4`) aligns captured camera frames with the target position from `N` frames earlier to compensate for camera ISP and pipeline latency.
- Click mode is automatically disabled during Lissajous calibration.
