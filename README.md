# Final Project – Puzzlebot with ROS2, YOLOv8 and Velocity Control

This project implements an autonomous navigation and object detection system for a **Puzzlebot** using **ROS2**, computer vision with **YOLOv8**, and control based on traffic signs, traffic lights, and line following.

## Main Features
- **Object and traffic light detection** using [YOLOv8](https://github.com/ultralytics/ultralytics).
- **Line following** via OpenCV image processing.
- **Velocity and steering control** based on:
  - Line following error.
  - Detected traffic signs (turn left, roundabout, straight, stop, workers).
  - Traffic light states (red, yellow, green).
- **ROS2 topics for modular integration**.

## Project Structure
```
├── models/
│   ├── best_actualizado.pt     # YOLOv8 model trained for traffic sign detection
│   ├── best_semaforo.pt        # YOLOv8 model trained for traffic light detection
├── detector_objetos.py         # ROS2 node for object detection
├── semaforos.py                # ROS2 node for traffic light detection
├── nodes.py                    # ROS2 node for line following
├── velocidad.py                # ROS2 node for velocity and steering control
```

## Dependencies

```bash
# ROS2 (example: Humble)
sudo apt install ros-humble-desktop

# OpenCV and dependencies
pip install opencv-python cv_bridge numpy

# YOLOv8
pip install ultralytics

# ROS2 messages
sudo apt install ros-humble-sensor-msgs ros-humble-std-msgs ros-humble-geometry-msgs
```

## ROS2 Topics

| Node               | Publishes to                | Subscribes to                 |
|--------------------|-----------------------------|--------------------------------|
| `detector_objetos` | `/detected_labels`          | `/video_source/raw`           |
| `semaforos`        | `/signal_value`             | `/video_source/raw`           |
| `line_follower`    | `/error`, `/FindContour`, `/processed_img` | `/video_source/raw` |
| `velocidad`        | `/cmd_vel`                  | `/error`, `/FindContour`, `/detected_labels`, `/signal_value`, `/VelocityEncL`, `/VelocityEncR` |

## Objective
The robot can **navigate autonomously**, follow a line on the ground, react to detected traffic signs and traffic lights through computer vision, and adjust its speed accordingly.

## Authors
Luis Antonio Zermeño De Gorordo | A01781835
Emilio Rizo De la Mora | A01721612
Jose Pablo Cedano Serna | A00832019
Rodrigo Escandón López Guerrero | A01704287
Omar Flores Sanchéz | A01383530
Luis Mario Lozoya Chairez | A00833364
Jorge Axel Castruita Bretado | A00832843
