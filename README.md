# Robot-Arm-Control-using-ROS-2
This project demonstrates how to control a robotic arm using **joint_state_publisher** and **MoveIt** with ROS 2 Humble.

## Overview

The project consists of two main tasks:

- **Task 1**: Controlling the robot arm using sliders (Joint State Publisher GUI).
- **Task 2**: Controlling the robot arm using MoveIt and Kinematics.

## Requirements

- Ubuntu 22.04
- ROS 2 Humble
- [smart-methods/Robot_Arm_ROS2](https://github.com/smart-methods/Robot_Arm_ROS2)
- Required ROS packages installed via `apt`

## Installation & Build

```bash
# Clone the project
cd ~/ros2_ws/src
git clone https://github.com/smart-methods/Robot_Arm_ROS2.git

# Install dependencies (if not already installed)
sudo apt update && sudo apt install -y \
  ros-humble-joint-state-publisher-gui \
  ros-humble-gazebo-ros \
  ros-humble-xacro \
  ros-humble-ros2-control \
  ros-humble-ros2-controllers \
  ros-humble-joint-state-broadcaster \
  ros-humble-joint-trajectory-controller \
  ros-humble-controller-manager \
  ros-humble-moveit \
  ros-humble-gazebo-ros2-control

# Build the workspace
cd ~/ros2_ws
colcon build

# Source the workspace
source install/setup.bash
```

## Task 1: Joint State Publisher GUI

1. Launch the robot model with joint sliders:
   ```bash
   ros2 launch arduinobot_description display.launch.xml
   ```
<img width="1077" height="1000" alt="Screenshot 2025-08-05 234601" src="https://github.com/user-attachments/assets/062e4cde-784d-4be3-927f-af0c3cb306f6" />


2. A window will appear with sliders for each joint. You can:
   - Move individual joints by dragging the sliders.
   - Press **Reset** to return all joints to the initial position.
<img width="1081" height="1115" alt="Screenshot 2025-08-05 235025" src="https://github.com/user-attachments/assets/86013ff7-c2b6-4cab-8955-b39b4378ece4" />

<img width="1065" height="998" alt="Screenshot 2025-08-05 235043" src="https://github.com/user-attachments/assets/dcd46c50-eb8b-452e-a301-f02be2304f52" />

3. To observe the published joint values:
   ```bash
   ros2 topic echo /joint_states
   ```
<img width="930" height="867" alt="Screenshot 2025-08-06 000152" src="https://github.com/user-attachments/assets/406ac9cc-ee61-454b-950c-203feb200823" />

## Task 2: MoveIt and Kinematics

1. Launch MoveIt interface:
   ```bash
   ros2 launch arduinobot_moveit_config demo.launch.py
   ```
<img width="1439" height="1008" alt="Screenshot 2025-08-06 001846" src="https://github.com/user-attachments/assets/173a057b-b7c1-49e6-9537-d8f1ffe3f324" />

2. In RViz with MoveIt panel:
   - You can drag the end-effector in any direction.
   - Use interactive markers to move the arm **up**, **down**, or to any custom pose.
   - Click **Plan and Execute** to apply the movement.

## Media

Here are some screenshots from the tasks:

- 🔧 Adjusting sliders in Joint State Publisher GUI<img width="1081" height="1115" alt="Screenshot 2025-08-05 235025" src="https://github.com/user-attachments/assets/506b9283-1ab3-45fe-bf60-94d92bb99a22" />

- 🔁 Clicking **Reset** to return to initial pose<img width="1065" height="998" alt="Screenshot 2025-08-05 235043" src="https://github.com/user-attachments/assets/4e6d5e04-a018-485e-8a30-769a4bbb6383" />

- 🦾 Moving arm **up** and **down** in MoveIt interface
  <img width="1447" height="1014" alt="Screenshot 2025-08-06 002825" src="https://github.com/user-attachments/assets/7960603d-5150-4201-8e20-1f2a61c2e35f" />
  <img width="1445" height="1007" alt="Screenshot 2025-08-06 001904" src="https://github.com/user-attachments/assets/d8a2a442-3eb9-4a8b-9b2a-de5c21fa28e0" />


