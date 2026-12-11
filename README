# Realtime Pose Estimation with MediaPipe and OpenCV

A Python project that detects human pose landmarks in a video using MediaPipe Pose and visualizes the results with OpenCV.

The application reads `sample_video/1.mp4`, detects 33 pose landmarks, draws the pose skeleton, highlights the right elbow (landmark 14), and displays the estimated frames per second (FPS).

## Features

- Real-time pose landmark detection
- MediaPipe pose skeleton visualization
- Landmark position extraction as pixel coordinates
- FPS counter
- Highlighting of pose landmark 14
- Video-file playback with OpenCV

## Requirements

- Python 3.10 or 3.11
- A working webcam is not required because the default input is a local video file
- Windows, macOS, or Linux

The Python dependencies are listed in `requirements.txt`:

- `mediapipe==0.10.21`
- `opencv-python`
- `opencv-contrib-python`
- `numpy`
- `tensorflow`

## Project Structure

```text
.
|-- main.py
|-- README
|-- requirements.txt
`-- sample_video/
    `-- 1.mp4
```

## Installation

### 1. Clone or download the project

```bash
git clone <repository-url>
cd "Pose Estimation Realtime using MediaPipe and OpenCV (11-12-2026)"
```

### 2. Create and activate a virtual environment

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On Windows Command Prompt:

```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running the Project

From the project directory, run:

```bash
python main.py
```

An OpenCV window named `Image` will open and play the video with pose landmarks drawn over it.

- Press `q` to stop the program.
- The blue number in the top-left area is the estimated FPS.
- The red circle marks pose landmark 14, which is the right elbow in MediaPipe's pose model.

## Using Your Own Video

Update the video path in `main()` inside `main.py`:

```python
cap = cv2.VideoCapture("sample_video/1.mp4")
```

For example:

```python
cap = cv2.VideoCapture("sample_video/my_video.mp4")
```

You can also use a webcam by passing the camera index instead:

```python
cap = cv2.VideoCapture(0)
```

## How It Works

The `poseDetector` class wraps MediaPipe Pose:

1. OpenCV reads each video frame.
2. The frame is converted from BGR to RGB for MediaPipe.
3. MediaPipe detects and tracks pose landmarks.
4. OpenCV draws the pose connections and landmark positions.
5. MediaPipe landmark coordinates are normalized to values between `0` and `1`; the project converts them to pixel coordinates using the frame width and height.

The `findPose()` method processes and draws the detected pose.  
The `findPosition()` method returns a list containing:

```python
[landmark_id, x_pixel, y_pixel]
```

## Pose Detector Settings

The detector can be configured when creating it:

```python
detector = poseDetector(
    mode=False,
    upBody=False,
    smooth=True,
    detectionCon=0.5,
    trackCon=0.5
)
```

| Setting | Description |
| --- | --- |
| `mode` | Uses static image mode when `True`; video/stream mode when `False` |
| `upBody` | Enables segmentation; not limited to upper-body detection |
| `smooth` | Smooths landmarks between frames |
| `detectionCon` | Minimum confidence required to detect a pose |
| `trackCon` | Minimum confidence required to continue tracking |

## Troubleshooting

### The video window does not open

- Confirm that `sample_video/1.mp4` exists.
- Check that your OpenCV installation supports the video codec.
- Try an MP4 file encoded with H.264 or another codec supported by your system.

### `cv2` import error

Reinstall the OpenCV packages:

```bash
python -m pip install --force-reinstall opencv-python opencv-contrib-python
```

### MediaPipe compatibility error

Create a virtual environment with Python 3.10 or 3.11 and reinstall the pinned dependencies:

```bash
python -m pip install --force-reinstall -r requirements.txt
```

### Webcam cannot be opened

- Confirm that another application is not using the camera.
- Grant camera permissions to the terminal or IDE.
- Change `0` to another device index if multiple cameras are available.

## Possible Improvements

- Read video path or webcam index from command-line arguments
- Support processing and exporting a new output video
- Calculate angles or repetitions for exercise tracking
- Add pose-based movement classification
- Save landmark coordinates to CSV or JSON
- Provide a simple graphical interface