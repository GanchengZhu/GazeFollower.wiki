# Architecture & Components

GazeFollower is built around five modular components that can be used with defaults or replaced with custom implementations:

1. **Camera** (`gazefollower.camera.Camera`) — Default: `WebCamCamera`
2. **Face Alignment** (`gazefollower.face_alignment.FaceAlignment`) — Default: `MediaPipeFaceAlignment`
3. **Gaze Estimator** (`gazefollower.gaze_estimator.GazeEstimator`) — Default: `MGazeNetGazeEstimator`
4. **Calibration** (`gazefollower.calibration.Calibration`) — Default: `SVRCalibration`
5. **Filter** (`gazefollower.filter.Filter`) — Default: `HeuristicFilter` (alternative: `OneEuroFilter`)

---

## Face & Eye Patch Processing (`MediaPipeFaceAlignment`)

`MediaPipeFaceAlignment` is the default and standard face alignment module:

- Supports both the modern **MediaPipe Tasks API** (`FaceLandmarker` using bundled `face_landmarker.task` with CPU delegate) and the legacy `mp.solutions.face_mesh` API as a fallback.
- Computes:
  - **Face bounding box** (`face_rect`): Square-adjusted bounding region derived from all 478 facial landmarks.
  - **Left & Right eye patches** (`left_rect`, `right_rect`): Cropped proportionally around eye corner landmarks (`33`/`133` and `362`/`263`) with 20% inter-canthal horizontal padding and 0.75 aspect ratio.
  - **Eye openness** (`left_eye_openness`, `right_eye_openness`): Polygon area of the eye contour vertices for blink filtering.
- Optional **1-Euro temporal smoothing** on bounding boxes and landmarks via `enable_filter=True`.

---

## Gaze Estimation (`MGazeNetGazeEstimator`)

`MGazeNetGazeEstimator` runs a deep neural network via the **MNN** inference engine (`base.mnn` bundled in `gazefollower/res/model_weights/`):

- Inputs:
  - `face`: `224×224×3` normalized face patch
  - `left`, `right`: `112×112×3` normalized eye patches
  - `rect`: 12-D normalized bounding-box geometry vector `[f_w, f_h, f_x, f_y, le_w, le_h, le_x, le_y, re_w, re_h, re_x, re_y]`
- Outputs raw gaze coordinates and high-level gaze feature vectors used by `SVRCalibration`.

To use a custom MNN model (such as the 32M-image base model):

```python
from gazefollower import GazeFollower
from gazefollower.gaze_estimator import MGazeNetGazeEstimator

gf = GazeFollower(gaze_estimator=MGazeNetGazeEstimator(model_path="path/to/model.mnn"))
```

---

## Multiprocessing Mode (`MultiprocessGazeFollower`)

By default (`config.use_multiprocessing = True`), instantiating `GazeFollower()` returns a `MultiprocessGazeFollower` with an identical API:

- Camera capture, `MediaPipeFaceAlignment`, `MGazeNetGazeEstimator`, `SVRCalibration.predict()`, and gaze filtering run inside a dedicated child process (`spawn`).
- The main process handles stimulus rendering (PyGame / PsychoPy) and calibration UI without GIL blocking.
- If you pass a custom non-`WebCamCamera` instance or set `use_multiprocessing=False`, GazeFollower automatically runs in single-process multithreaded mode.

---

## Customizing Components

You can subclass any abstract base class and pass your custom object into `GazeFollower(...)`:

```python
import numpy as np
from typing import Tuple
from gazefollower import GazeFollower
from gazefollower.calibration import Calibration

class CustomCalibration(Calibration):
    def __init__(self):
        super().__init__()
        self.has_calibrated = False

    def calibrate(self, features: np.ndarray, labels: np.ndarray, ids=None) -> Tuple[bool, float, np.ndarray]:
        # Fit your model here and return (success, mean_error, predictions)
        self.has_calibrated = True
        return True, 0.0, labels

    def predict(self, features: np.ndarray, estimated_coordinate: Tuple[float, float]) -> Tuple[bool, Tuple[float, float]]:
        if not self.has_calibrated:
            return False, estimated_coordinate
        return True, estimated_coordinate

    def save_model(self) -> bool:
        return True

    def release(self):
        pass

gf = GazeFollower(calibration=CustomCalibration(), use_multiprocessing=False)
```

For full examples of custom `PolyCalibration` and custom `Camera` implementations, see [MORE_INFO.md](https://github.com/GanchengZhu/GazeFollower/blob/main/MORE_INFO.md).
