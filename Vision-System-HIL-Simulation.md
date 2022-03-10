# Overview

Purpose: To perform hardware verification of the Vision System with the target detection program and
target localization program

# Procedure
## Target detection HIL
### 1. Set up ROS nodes.
I. Open and source a new terminal. Launch raspicam_node.

>`cd ~/catkin_ws/`
>`source ./devel/setup.bash`
>`roslaunch raspicam_node camerav2_1280x720_g9.launch`

II. Open and source new terminal. Launch g9_target_detection.

`cd ~/catkin_ws/`
source ./devel/setup.bash`
rosrun g9_target_detection g9_target_detection.py`

III. Open a new terminal and run rqt. Select Plugins > Visualization > Image View. Select the \target_detection\image_raw\compressed topic from the dropdown menu.

`rqt`
