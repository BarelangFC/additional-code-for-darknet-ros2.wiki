### Prerequisite
1. Ubuntu 20.04 (jetpack 4.6 and above)
2. ROS2 Foxy
3. ROS2 USB_CAM node

### Install and Setup
1. Install usb_cam
```bash
sudo apt get install ros-foxy-usb-cam
```
2. Clone Repo
On Terminal :
```bash
git clone https://github.com/Ar-Ray-code/darknet_ros_fp16 --recursive ~/bfc-ros2/src/darknet_ros_fp16
bfc-ros2/src/darknet_ros_fp16/darknet_ros/rm_darknet_CMakeLists.sh
```
3. Copy and replace all file/folder on this repository to :
--> ~/bfc-ros2/src/darknet_ros_fp16/darknet_ros/darknet_ros
4. Compile the workspace
On Terminal :
```bash
cd ~/bfc-ros2/
colcon build --symlink-install
```
5. Run Program
```bash
source ~/bfc-ros2/install/setup.bash
ros2 launch darknet_ros darknet_ros.launch.py
```

from : https://github.com/Ar-Ray-code/darknet_ros_fp16

