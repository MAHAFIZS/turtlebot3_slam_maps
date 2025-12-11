# TurtleBot3 SLAM Maps

This repository contains maps generated using **TurtleBot3** and **SLAM Toolbox** in ROS2 (Jazzy).

You can use these maps for navigation, simulation, or further SLAM experiments.

---

## 📁 Contents

| File | Description |
|------|-------------|
| `my_map.pgm` | The occupancy map image (grayscale) |
| `my_map.yaml` | Map metadata (resolution + origin) |

---

## 🚀 How it was generated

1. Launched Gazebo world with TurtleBot3:

   ```bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
Started SLAM Toolbox:

ros2 launch slam_toolbox online_async_launch.py


Teleoperated robot using keyboard:

ros2 run turtlebot3_teleop teleop_keyboard


Saved the map:

ros2 run nav2_map_server map_saver_cli -t map -f my_map
🖼️ Using the map

To use this map for navigation in ROS2:ros2 launch nav2_bringup nav2_tb3_simulation_launch.py map:="/path/to/my_map.yaml"
🧠 Contact

Created by M A Hafiz
