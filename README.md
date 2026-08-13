# Distance and Speed Measurement Using a Single Camera

This project measures the distance and linear speed of a detected object (implemented using face detection) from a single camera feed using OpenCV and basic geometric relationships.

**Key idea:** compute the camera focal length from a reference image with a known object width and distance, then use that focal length to estimate object distance in subsequent frames. Speed is estimated from the change in distance over time.


## Features

- Detects faces in the camera/video feed using a Haar Cascade classifier ([haarcascade_frontalface_default.xml](haarcascade_frontalface_default.xml)).
- Computes camera focal length from a reference image and known real-world object width and distance.
- Estimates object distance (in meters) for detected faces in each frame.
- Estimates object speed (in meters/second) from distance change over time and displays a running average.
- Overlays visual annotations (bounding/guide lines, distance and speed text) on the live feed and writes processed frames to an output video file (`output21.mp4`).

## Files of interest

- [Speed/distance_speed.py](Speed/distance_speed.py#L1-L400) — main script that runs the camera feed, detects faces, calculates distance and speed, and saves the output video.
- [haarcascade_frontalface_default.xml](haarcascade_frontalface_default.xml) — pre-trained Haar cascade used for face detection.
- `Ref_image.png` (expected in the project root) — reference image used to compute focal length. Place a reference image and update `Known_distance` / `Known_width` in the script to match the measurement used when capturing the reference image.

## Requirements

- Python 3.8-3.11 is recommended on macOS. Python 3.12 may still fail to install `opencv-python` because prebuilt macOS wheels are not always available for that interpreter.
- OpenCV (`opencv-python`) — tested with OpenCV 4.9.x
- NumPy


### Recommended install (Unix / macOS)

```bash
python3 -m venv env
source env/bin/activate
pip install --upgrade pip
pip install opencv-python numpy
```

If `pip install opencv-python` fails on macOS, try one of the following:

- Use Python 3.11 or earlier, where OpenCV wheels are more reliably available on macOS.
- Install OpenCV via Homebrew/Conda and then install NumPy separately.

### Recommended install (Windows 11 laptop)

Open PowerShell (recommended) or Command Prompt and run:

PowerShell (recommended):

```powershell
python -m venv env
# Activate the virtual environment in PowerShell
# If activation is blocked due to execution policy, run PowerShell as Administrator and:
# Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\env\Scripts\Activate.ps1
pip install --upgrade pip
pip install opencv-python numpy
```

Command Prompt (cmd.exe):

```cmd
python -m venv env
env\Scripts\activate.bat
pip install --upgrade pip
pip install opencv-python numpy
```

Notes for Windows:

- If `import cv2` fails with a runtime error, installing the Microsoft Visual C++ Redistributable (x64) for Visual Studio 2015-2022 often resolves it.
- Ensure Python added to PATH or use the full python path from the installer.
- If another application is using the camera (Teams, Zoom, etc.), close it before running the script.
- Allow camera access for desktop apps: Settings > Privacy & security > Camera and enable camera access for apps and desktop apps.

If you already have the repository virtual environment in `env/`, activate it with the appropriate command for your shell (see above).

## Configuration

- `Known_distance` and `Known_width` (in `Speed/distance_speed.py`) must match the real-world distance and width used for the reference image. Those variables are in inches by default in the script.
- The script expects the reference image and Haar cascade to be relative to the `Speed/` folder as configured in the code. To run without modifying paths, change directory into `Speed/` before running the script so the relative paths resolve correctly.

Important variables in `Speed/distance_speed.py`:

- `Known_distance` — measured distance from camera to reference object (inches by default)
- `Known_width` — real-world width of the reference object (inches by default)
- `capID` — camera index (0 = default webcam)
- `out` — output video filename (`output21.mp4` by default)

## Usage

1. Ensure the Haar cascade file (`haarcascade_frontalface_default.xml`) and your `Ref_image.png` (reference image) are placed so their paths match the script's expectations. A safe approach is:

Unix/macOS:

```bash
cp haarcascade_frontalface_default.xml ../
cp Ref_image.png ../
cd Speed
python3 distance_speed.py
```

Windows (PowerShell):

```powershell
# From repository root
Copy-Item .\haarcascade_frontalface_default.xml ..\
Copy-Item .\Ref_image.png ..\
cd Speed
python distance_speed.py
```

Windows (Command Prompt):

```cmd
copy haarcascade_frontalface_default.xml ..
copy Ref_image.png ..
cd Speed
python distance_speed.py
```

2. While the program runs it will open a window named `frame` showing the live feed with overlays. Press `q` to quit.

3. The processed video will be saved as `output21.mp4` in the `Speed/` directory.

If the camera does not open on Windows, check Settings > Privacy & security > Camera to ensure access is enabled for desktop apps and for the system.

## How it works (brief)

- The script detects faces using the Haar cascade and measures the width of the detected face region in pixels.
- A focal length is computed from the reference image using the formula: `focal_length = (width_in_image * known_distance) / real_width`.
- Distance is computed as: `distance = (real_face_width * focal_length) / face_width_in_frame`, then converted to meters.
- Speed is computed by dividing the change in distance (meters) by elapsed time between frames and averaged over recent samples for stability.

## Notes and Troubleshooting

- Run the script from the `Speed/` directory (see Usage) so the script's relative paths resolve correctly.
- If no face is detected, ensure the camera is pointing at a visible face and that the Haar cascade file is accessible at the path used in the script.
- On Windows, make sure the camera is enabled in Settings and not in use by other apps (Teams, Zoom, Camera app, etc.).
- On macOS, if `pip install opencv-python` fails with Python 3.12, try using Python 3.11 or earlier, or install OpenCV via Homebrew/Conda before installing NumPy.
- If you see large fluctuations in distance/speed, improve accuracy by:
  - Using a precise reference image where the object's real width and distance are known.
  - Using a larger reference object or measuring a body part with less variation.
  - Increasing smoothing/averaging values in the code.
- To capture from a different camera, change `capID` in `Speed/distance_speed.py`.
- If the OpenCV wheel triggers a missing runtime error on Windows, install the Microsoft Visual C++ Redistributable (x64) for Visual Studio 2015-2022.


---

If any Windows-specific problems are encountered (execution policy, camera permission issues, or cv2 import errors), share the exact error message and the current shell (PowerShell/Command Prompt) and assistance can be provided with targeted steps.
