# RE702-Midterm-TurtleBot4-Autonomous-Navigation
### *"Autonomous Delivery Robot using ROS 2 Jazzy & TurtleBot4"*
## 🧩 Project Overview
This project is an implementation of Localization, Mapping, and Navigation integration on the TurtleBot4 robot using ROS 2 Jazzy. The case study used is the autonomous delivery of item from Room 203 to the BRAIL Lobby (2nd Floor – Main Building of Batam State Polytechnic).

Robots can perform:
- Localization
- Environment mapping
- Autonomous navigation (Nav2)
- Simulation of the pick & place process using buzzer indicators

Buzzer indicator:
- 1 beep → robot “picks up item” in Room 203
- 2 beeps → robot “delivers item” in the BRAIL Lobby

## 🚀 Key Features
- Autonomous Navigation using Nav2
- SLAM using SLAM Toolbox
- Map saving
- Automatic pick & place program
- Buzzer as indicator
- Compatible with TurtleBot4
- Complete integration of Setup → Mapping → Navigation

## 1️⃣ Setup & Connection to TurtleBot4
Via Ethernet:
```
ssh ubuntu@192.168.185.3
```
Via WiFi:
```
ssh ubuntu@robot_ip
```

## 2️⃣ Mapping (Generate Map)
Run SLAM on the TurtleBot4 terminal:
```
ros2 launch turtlebot4_navigation slam.launch.py
```
On the laptop/PC terminal connected to TurtleBot4, run visualization (RViz):
```
ros2 launch turtlebot4_viz view_navigation.launch.py
```
Run the teleop keyboard to control the robot's movements on the TurtleBot4 terminal:
```
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true
```
Save Map:
```
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap "name:
  data: 'map_name'"
```

## 3️⃣ Localization
Run after the map has been generated in the TurtleBot4 terminal:
```
ros2 launch turtlebot4_navigation localization.launch.py map:=path/ke/map.yaml
```

## 4️⃣ Navigation
Launch Navigation on the TurtleBot4 terminal:
```
ros2 launch turtlebot4_navigation nav2.launch.py
```
On the laptop/PC terminal connected to TurtleBot4, run visualization (RViz):
```
ros2 launch turtlebot4_viz view_navigation.launch.py
```

## 5️⃣ Build Package from This Repository
Create a workspace in the laptop/PC terminal:
```
mkdir ros2_ws/src
cd ros2_ws/src
```
Clone repository:
```
https://github.com/Ftryasalsa/RE702-Midterm-TurtleBot4-Autonomous-Navigation.git
```
Build workspace:
```
cd ..
colcon build
source install/setup.bash
```

## 6️⃣ Program Pick & Place
Run the program in the laptop/PC terminal:
```
ros2 run re702_midterm_localization_mapping navigation
```

## 📷 Demo / Documentation
Link: https://youtu.be/Sm0gHFnYZz4

##
*Noted: To understand the setup, mapping, and navigation processes in depth, you can visit the official documentation at the following link:*
https://turtlebot.github.io/turtlebot4-user-manual/
