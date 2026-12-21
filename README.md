# SACRID AMR Vision Pipeline

SACRID is an autonomous mobile robot for inventory scanning, built by an 11-person team at the Robotics Club, IIT Delhi. This repository contains the vision pipeline for reading QR labels in dark, narrow aisles and recording their payloads and locations. The robot's separate SLAM stack supplies pose data.

![SACRID vision pipeline from camera capture to inventory logging](images/overall_pipeline.png)

## How it works

1. **Scan the rack.** A two-servo mount aims the camera. The scanner manages illumination, captures multiple frames, and selects the sharpest one.
2. **Rectify and decode.** The processor uses camera calibration and orientation to correct perspective. It locates QR labels, decodes their payloads, and saves annotated images.
3. **Locate and log.** Camera geometry and the robot's pose place each detection in the global frame. The inventory log deduplicates detections by payload and position.

The vision coordinator runs camera capture and image processing in separate processes connected by a queue. [QR processing diagram](images/QR_pipeline.png) · [Coordinate frames](images/Coordinate_frames.png) · [Function map](images/function_names.png)

## Repository contents

| Path | Purpose |
| --- | --- |
| [`bot_scanning/visionNode.py`](bot_scanning/visionNode.py) | Coordinates scanning and image-processing workers |
| [`bot_scanning/Scanner.py`](bot_scanning/Scanner.py) | Camera capture, lighting, and scan motion |
| [`bot_scanning/Processor.py`](bot_scanning/Processor.py) | Rectification, QR decoding, localization, and inventory logging |
| [`bot_scanning/servoBoard.py`](bot_scanning/servoBoard.py) | Serial interface to the servo board |
| [`bot_scanning/z_control_service.py`](bot_scanning/z_control_service.py) | ROS 2 service for vertical positioning |
| [`config/`](config/) | Hardware configuration, session settings, and QR model files |
| [Camera calibration assets](bot_scanning/callibration_images/) | Camera calibration images and results |
| [`output/inventory.csv`](output/inventory.csv) | Example inventory log |

## Bring up the vision package

1. In a sourced ROS 2 environment, place this repository in the workspace's `src/` directory. The [package manifest](package.xml) lists ROS 2 dependencies. The vision code also uses OpenCV, NumPy, PyYAML, PySerial, Requests, and QRDet.
2. Review [`config/config.yaml`](config/config.yaml) for the camera, servo, and output settings on your robot. The [calibration script](bot_scanning/callibrate_K.py) and [calibration results](bot_scanning/callibration_images/calibration_results.csv) document the original camera setup.
3. From the workspace root, run `colcon build --packages-select bot_scanning`. Source the resulting workspace before using the ROS 2 service or integrating the vision coordinator into the robot's control stack.
4. Use the [first](bot_scanning/test_vision1.py) and [second](bot_scanning/test_vision2.py) hardware smoke-test scenarios to check scanner and inventory integration on the configured robot.

## Project credits

The vision pipeline was developed by [Mahesh Pareek](https://github.com/Mahesh-pareek), [Preesha Agrawal](https://github.com/Preesha07), and [Siddhant Agrawal](https://github.com/Siddhant-135) as part of Team SACRID. This copy is based on the team's upstream repository and retains its [Apache 2.0 license](LICENSE). [Upstream source](https://github.com/Siddhant-135/SACRID-Vision-Pipeline/tree/7e57ee6399386eda5c5866e0713fa2d64e0526a7)
