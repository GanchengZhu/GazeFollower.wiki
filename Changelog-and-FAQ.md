# Changelog & FAQ

## Changelog

### Version 1.1.1
- **Calibration**: Removed `MultivariateRidgeCalibration` and restored `SVRCalibration` as the default calibration algorithm in both single-process and multiprocessing modes.
- **SVR Model Persistence & Multiprocessing Sync**: Fixed `SVRCalibration` OpenCV `SVM.load()` model loading and added automatic SVR model synchronization to the multiprocessing worker process after calibration.
- **Face Alignment**: Removed `BlazeFaceAlignment` and `blaze_face.mnn`; standardized on `MediaPipeFaceAlignment` for default face and eye patch extraction.
- **Documentation**: Published comprehensive GitHub Wiki documentation covering installation, configuration, calibration, architecture, and API reference.

### Version 1.0.2
- Updated `MGazeNetGazeEstimator` to use the MNN Module API.
- Fixed MediaPipe compatibility.

### Version 1.0.1
- Added compatibility for Python 3.7 – 3.13.
- Relaxed version pins in `requirements.txt`.

---

## Frequently Asked Questions (FAQ)

### 1. How do I request the 32-million-image base model?
The repository ships with a model trained on 7 million images (`base.mnn`), which works well for most use cases. For academic research access to the 32-million-image base model (and fine-tuning code), please email `zhiguo@zju.edu.cn` using the template in [README.md](https://github.com/GanchengZhu/GazeFollower#note).

### 2. Why should I put my code inside `if __name__ == "__main__":`?
`GazeFollower` enables multiprocessing (`spawn` context) by default so heavy neural network inference does not block your experiment window. On Windows and macOS, `spawn` re-imports your main script, so guarding entry-point code with `if __name__ == "__main__":` prevents recursive process spawning.

### 3. How do I disable multiprocessing?
Pass `use_multiprocessing=False` to `GazeFollower(...)` or set `config.use_multiprocessing = False`:

```python
gf = GazeFollower(use_multiprocessing=False)
```

### 4. Where are SVR calibration models saved?
By default, `SVRCalibration` saves `svr_x.xml` and `svr_y.xml` under `~/GazeFollower/calibration/`. You can customize this location via `SVRCalibration(model_save_path="...")`.

### 5. Which calibration mode should I choose?
- **13-Point (Default)**: Best overall accuracy across the full screen.
- **9-Point**: Faster calibration with good accuracy.
- **5-Point**: Quickest setup for short demos or child/clinical studies.
- **Lissajous (`0`)**: Smooth-pursuit calibration when continuous eye movement is preferred over discrete fixations.
