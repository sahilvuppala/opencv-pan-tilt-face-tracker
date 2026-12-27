# OpenCV-Based Pan-Tilt Mechanism for Real-Time Face Tracking

This educational project reproduces and adapts [Owen O'Brien's Face-Tracking-Turret](https://github.com/OwenTheGreenBean/Face-Tracking-Turret/tree/main). O'Brien designed the mechanism and wrote the original tracking code.

**Expo result:** The prototype demonstrated horizontal tracking (pan). Print tolerances mechanically restricted tilt.

## How it works

OpenCV uses a Haar cascade to detect frontal faces in webcam frames. Python draws a green box around each face and sends the box's upper-left coordinates to the Arduino over USB serial at 9600 baud. The Arduino maps the coordinates to pan and tilt servo angles.

## Components and software

- Computer with a webcam, Python 3, NumPy, OpenCV and pySerial
- Arduino board, USB data cable, Arduino IDE and Servo library
- Two servos, suitable servo power supply, wiring and a 3D-printed pan-tilt assembly

See O'Brien's [3D files](https://github.com/OwenTheGreenBean/Face-Tracking-Turret/tree/main/3D_files) and [wiring reference](https://github.com/OwenTheGreenBean/Face-Tracking-Turret/tree/main/Wiring) for the original build.

## Setup

1. Connect the pan servo signal to digital pin **2** and tilt to **3**. Connect the servo supply ground to Arduino ground. Check that both axes move freely before powering the servos.
2. Open [Face_tracking.ino](arduino/Face_tracking/Face_tracking.ino) in the Arduino IDE. Install the Servo library if needed, select the board and port, and upload the sketch. Close Serial Monitor to free the port.
3. From the repository root in Windows PowerShell, create a virtual environment and install the dependencies.

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

4. In [face_Detection.py](python/face_Detection.py), replace `COM5` with the board's port if different. All three scripts use camera index `0`. If needed, change `cv2.VideoCapture(0)` in each script to select your webcam.

## Operation

Run one command at a time from the repository root. Press the indicated lowercase key in the video window to exit before starting the next script.

| Command | What to check | Exit |
| --- | --- | --- |
| `python python/camera_test.py` | The webcam preview opens. | `q` |
| `python python/face_detection_test.py` | Green boxes appear around detected faces without an Arduino connected. | `q` |
| `python python/face_Detection.py` | With the Arduino connected, move one face left and right and observe the pan response. | `d` |

## Limitations

- The sketch assumes a 1920 × 1080 frame. Python does not request that resolution, so a different webcam resolution can change the range of motion.
- The tracker sends coordinates for every detected face. It does not select one person to follow.
- The sketch commands both servos even if the printed assembly restricts tilt.

## Attribution and license

Owen O'Brien's [Arduino sketch](https://github.com/OwenTheGreenBean/Face-Tracking-Turret/blob/main/Arduino_Code/Face_tracking.ino) is unchanged. The expo implementation by **sahilvuppala** adapts [O'Brien's Python tracker](https://github.com/OwenTheGreenBean/Face-Tracking-Turret/blob/main/Webcam_Python/face_Detection.py) by setting the Windows serial port to `COM5` and waiting two seconds after opening it. This repository also includes standalone webcam and face detection checks.

[MIT License](LICENSE) · Copyright (c) 2024 Owen O'Brien
