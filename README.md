# Autonomous Factory Line Sorting System

An autonomous, vision-guided pick-and-place system that detects defective parts (red cubes) on a conveyor belt and removes them with a 6-DOF robotic arm, with no human intervention. Built in simulation with **ROS 2**, **Gazebo Harmonic**, and **OpenCV**.

<!-- Add a GIF or screenshot of the arm picking a red cube here -->
<!-- ![Demo](docs/demo.gif) -->

---

## Motivation

Manual sorting of defective parts in manufacturing is inefficient (operators fatigue and lose focus), costly (repetitive labor), and error-prone (small defects get missed at high speed). This project automates that step with computer vision and a robotic arm.

## Overview

| Component | Details |
|---|---|
| Robot arm | Mycobot 280 (6-DOF collaborative robot) |
| End-effector | Parallel gripper |
| Sensor | Intel RealSense D435 RGB-D camera |
| Environment | Industrial conveyor belt |
| Middleware | ROS 2 |
| Simulator | Gazebo Harmonic |
| Vision | OpenCV (HSV masking + contour detection) |
| Language | Python 3 |

## System Architecture

```
 Camera (RealSense D435)
          │  RGB-D images
          ▼
   ┌───────────────┐   detected red part     ┌──────────────────┐
   │  Vision Node  │ ──────────────────────▶ │  Control Node    │
   │ (OpenCV, HSV) │   + stability status    │ (state machine)  │
   └───────────────┘                         └────────┬─────────┘
                                                      │ joint / gripper commands
                                                      ▼
                                          Mycobot 280 + gripper (Gazebo)
                                                      ▲
                                                      │ stop / go
                                             Conveyor belt logic
```

## How It Works

### Vision (the "eyes")
- Converts frames to the **HSV** color space and thresholds for **red**, so defective parts are separated from good (green/blue) ones.
- Applies masking and contour detection to filter background noise and locate the part.
- Runs a **stability check**: the arm is triggered only after the part has stopped moving, which prevents missed grasps.

### Control (the "brain")
The arm is driven by an 8-state machine:

| # | State | Description |
|---|---|---|
| 1 | `HOME` | Initial ready position |
| 2 | `APPROACH` | Move above the detected part |
| 3 | `LAND` | Lower the gripper to the object height |
| 4 | `GRASP` | Close the gripper on the red cube |
| 5 | `LIFT` | Raise the part to clear the conveyor |
| 6 | `ROTATE` | Move the arm to the discard bin |
| 7 | `DROP` | Release the part |
| 8 | `RESET` | Return to `HOME` and wait for the next part |

### Conveyor synchronization
Stop-and-go belt logic positions parts so the vision node can lock onto them before the arm moves. Slow, precise trajectories are used to keep grasp success high.

## Repository Structure

```
.
├── src/                  # ROS 2 packages (vision, control, simulation)
└── launch_capstone.sh    # One-command launcher for the full system
```

## Getting Started

### Prerequisites
- Ubuntu with **ROS 2** installed (add your exact distro here)
- **Gazebo Harmonic**
- Python 3 and OpenCV (`pip install opencv-python numpy`)
- ROS 2 / Gazebo bridge packages used by the simulation

### Build and run

```bash
git clone https://github.com/Abdelrahman-emad-negm/Robotics_Capstone_Mycobot.git
cd Robotics_Capstone_Mycobot

# Build the workspace (adjust if your packages live elsewhere)
colcon build
source install/setup.bash

# Launch the full system: simulation, vision, and control
chmod +x launch_capstone.sh
./launch_capstone.sh
```

After launch, no user input is required: the system detects, picks, and discards red parts autonomously.

## Results

- **Full autonomy** after the initial launch.
- **Selective sorting:** reliably separates defective (red) parts from good (green/blue) ones.
- **Reliable grasping** thanks to the stability check and slow, precise trajectories.

## Future Work

- **Deep-learning defect detection** (e.g., YOLOv8) for subtler defects such as scratches and dents.
- **Higher throughput** through optimized trajectory planning.
- **Multi-arm coordination** on a single line.

## Team

Developed as a team capstone project. This repository is a fork of [Mostafa-Abdelrahim/Robotics_Capstone_Mycobot](https://github.com/Mostafa-Abdelrahim/Robotics_Capstone_Mycobot).

<!-- Add team member names and roles here -->

## Acknowledgments

Built with [ROS 2](https://docs.ros.org/), [Gazebo](https://gazebosim.org/), [OpenCV](https://opencv.org/), and the Elephant Robotics Mycobot 280 model.
