# Driver-Drowsiness-Detection
A real-time driver drowsiness monitoring prototype built with Python, OpenCV, and dlib. It uses a webcam to locate facial landmarks, measures eye closure with the Eye Aspect Ratio (EAR), and plays escalating audio alarms when prolonged eye closure suggests drowsiness.
A real-time driver drowsiness monitoring prototype built with Python, OpenCV, and dlib. It uses a webcam to locate facial landmarks, measures eye closure with the Eye Aspect Ratio (EAR), and plays escalating audio alarms when prolonged eye closure suggests drowsiness.

> **Safety notice:** This is an educational prototype, not a certified driver monitoring or safety system. It can miss drowsiness or trigger false alarms. Do not rely on it to make driving safer or replace rest, safe driving practices, or validated vehicle safety equipment.

## Features

- Real-time webcam capture and face detection
- 68-point facial landmark detection to locate the eyes
- Image preprocessing intended to reduce lighting-related detection errors
- Eye Aspect Ratio (EAR) measurement and eye-closure timing
- Three drowsiness levels classified with a simple K-nearest-neighbors (KNN) routine
- Different audio alarms for different detected levels
- Optional camera frame-rate helper and a Jupyter notebook

## How it works

1. Capture frames from the default webcam.
2. Convert and preprocess each frame to improve face and eye detection under varying light.
3. Detect a face and its 68 facial landmarks with dlib; calculate the EAR for both eyes.
4. Track prolonged eye closure and related timing values.
5. Classify the event into a drowsiness level and play the corresponding alarm.

## Repository files

- `drowsiness_detector.py` — main webcam detection program
- `light_remover.py` — image lighting preprocessing
- `make_train_data.py` — creates and classifies the small KNN training data used by the prototype
- `ringing_alarm.py` — chooses and plays alarm sounds
- `check_cam_fps.py` — optional camera frame-rate helper
- `drowsiness_detector.ipynb` — Jupyter notebook version
- `shape_predictor_68_face_landmarks.dat` — dlib facial landmark model required by the script
- `*_alarm.wav`, `*_alarm.mp3`, `init_sound.mp3` — audio assets used by the program

## Requirements

- Python with working versions of OpenCV, dlib, imutils, NumPy, SciPy, and Matplotlib
- A webcam and speakers or headphones
- The dlib 68-point facial landmark model included in this repository

The original project was written for Python 3.6. Older dependency and Python assumptions may require adjustments on current systems, particularly when installing dlib. A compatible Python environment may be needed.

## Run

1. Clone or download this repository and open a terminal in its folder.
2. Create and activate a Python virtual environment if desired.
3. Install compatible versions of the required packages. For example:

   ```bash
   python -m pip install numpy scipy matplotlib opencv-python imutils dlib
   ```

4. Confirm `shape_predictor_68_face_landmarks.dat` and the alarm audio files are in the project folder. The script loads them using relative paths from its current working directory.
5. Start the detector:

   ```bash
   python drowsiness_detector.py
   ```

6. Allow webcam access and follow the on-screen initialization prompts. Press **q** in the video window to quit.

On Windows, `run.bat` starts the main script and keeps the terminal open after it exits.

## Notes

- The script uses webcam index `0` by default. If your camera is different, change `VideoStream(src=0)` in `drowsiness_detector.py`.
- The detector calibrates open-eye and closed-eye values at startup. Follow its prompts and keep your face visible to the camera.
- Lighting, camera placement, glasses, face position, and frame rate can affect detection.
- The bundled landmark model is a large file. If GitHub rejects it or you prefer not to store it in Git, distribute it separately and update the instructions with its download location.

## Acknowledgements

This project builds on the dlib facial landmark predictor and the Eye Aspect Ratio approach to blink and eye-closure detection. See the original references in the project history and source README for background.
