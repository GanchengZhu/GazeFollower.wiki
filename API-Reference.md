# API Reference

## `GazeFollower` / `MultiprocessGazeFollower`

```python
from gazefollower import GazeFollower

gf = GazeFollower(
    camera=None,              # Default: WebCamCamera()
    face_alignment=None,      # Default: MediaPipeFaceAlignment(...)
    gaze_estimator=None,      # Default: MGazeNetGazeEstimator()
    gaze_filter=None,         # Default: HeuristicFilter()
    calibration=None,         # Default: SVRCalibration()
    config=None,              # Default: DefaultConfig()
    use_multiprocessing=None, # Default: True (False for custom Camera)
)
```

### Methods

| Method | Description |
| --- | --- |
| `preview(win=None)` | Opens live camera preview showing face/eye bounding boxes and detection status. Press `SPACE` to close. |
| `calibrate(win=None)` | Runs the configured calibration UI, fits the calibration model, displays calibration accuracy, and lets the user accept or recalibrate. |
| `start_sampling()` | Starts continuous gaze tracking and sample recording. |
| `stop_sampling()` | Stops gaze tracking and recording. |
| `get_gaze_info() -> GazeInfo` | Returns the latest `GazeInfo` sample (or `None` before the first frame). |
| `send_trigger(trigger_num: int)` | Marks the next recorded sample with an integer event trigger code. |
| `add_subscriber(func, args=(), kwargs=None)` | Registers a callback invoked on new gaze samples. |
| `remove_subscriber(func)` | Unregisters a previously added subscriber callback. |
| `save_data(path: str)` | Copies recorded gaze samples to `path` (CSV). |
| `release()` | Releases camera, models, worker processes, and temporary files. |

---

## `GazeInfo`

Returned by `gf.get_gaze_info()`:

| Attribute | Type | Description |
| --- | --- | --- |
| `timestamp` | `int` | Capture timestamp |
| `status` | `bool` | `True` when gaze estimation succeeded |
| `raw_gaze_coordinates` | `np.ndarray` | Raw `(x, y)` prediction from `MGazeNetGazeEstimator` |
| `calibrated_gaze_coordinates` | `tuple` / `np.ndarray` | Calibrated `(x, y)` coordinates in screen pixels |
| `filtered_gaze_coordinates` | `tuple` / `np.ndarray` | Smoothed `(x, y)` coordinates in screen pixels |
| `features` | `np.ndarray` | Feature vector extracted by the gaze estimator |
| `left_openness` | `float` | Left eye openness metric |
| `right_openness` | `float` | Right eye openness metric |
| `tracking_state` | `TrackingState` | `SUCCESS`, `FACE_MISSING`, `OUT_OF_BOUNDARIES`, etc. |
| `event` | `EyeMovementEvent` | Detected eye movement event |

---

## `FaceInfo`

Produced by `MediaPipeFaceAlignment.detect(timestamp, image)`:

| Attribute | Type | Description |
| --- | --- | --- |
| `timestamp` | `int` | Frame timestamp |
| `status` | `bool` | `True` if a face is detected |
| `can_gaze_estimation` | `bool` | `True` if face and both eyes are within frame boundaries |
| `face_rect` | `list[int]` | `[x, y, w, h]` of face patch |
| `left_rect` | `list[int]` | `[x, y, w, h]` of left eye patch |
| `right_rect` | `list[int]` | `[x, y, w, h]` of right eye patch |
| `face_landmarks` | `np.ndarray` | `(478, 3)` facial landmark array |
| `left_eye_openness` | `float` | Left eye polygon area |
| `right_eye_openness` | `float` | Right eye polygon area |

---

## Filters

- **`HeuristicFilter()`** (Default): Lightweight velocity/jitter-aware heuristic smoothing filter.
- **`OneEuroFilter(freq=30.0, min_cutoff=1.0, beta=0.01, d_cutoff=1.0)`**: Adaptive low-pass filter that minimizes jitter during fixations while preserving responsiveness during saccades.

```python
from gazefollower import GazeFollower
from gazefollower.filter import OneEuroFilter

gf = GazeFollower(gaze_filter=OneEuroFilter(freq=30.0, min_cutoff=1.0, beta=0.01))
```
