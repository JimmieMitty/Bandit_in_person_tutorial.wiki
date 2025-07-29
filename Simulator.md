# The simulator 

## Docker-based installation Windows Guide 💻
⚠️ These instructions assume that you have a basic docker understanding and have already installed it. Please familiarize yourself using the [docker](http://wiki.ros.org/docker#Tutorials) tutorials.

First of all, open a terminal and pull the image of [tiago_tutorials](https://hub.docker.com/r/palroboticssl/tiago_tutorials):
```
docker pull palroboticssl/tiago_tutorials:noetic
```

Once that is done you'll need a way to view the docker container's GUI, the best way we've found to get this done is to run it through hosted screen. Please follow this tutorial [ROS2 Docker GUI Windows](https://youtu.be/qWuudNxFGOQ?si=4M5CigjDNoZAgk71&t=807)

Use the following command to run the docker container
```
docker run -it palroboticssl/tiago_tutorials:noetic
```

## Linux version 🐧
If you are running Linux please make sure it is on version 20.04 of Ubuntu. ⚠️ This is important as all packages are not available for future versions of Ubuntu.

### 1. Set up ROS packages sources
In order to install the required ROS packages for running TIAGo's simulation first, as explained in [ROS Noetic installation](http://wiki.ros.org/noetic/Installation/Ubuntu), it is required to include packages.ros.org in the debian sources:
```
sudo apt update
sudo apt install lsb-release # if you haven't already installed lsb-release
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
The set up the required keys to access the debian sources:
```
sudo apt install curl gnupg # if you haven't already installed curl or gnupg
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```
### 2. ROS packages installation
install use the following instruction 
```
sudo apt-get update
sudo apt-get install git wget ipython3 python3-rosinstall ros-noetic-desktop-full python3-catkin-tools python3-rosdep python-is-python3 ros-noetic-actionlib-tools ros-noetic-moveit-commander
```
Append the following command to **~/.bashrc** to allow any console to use the catkin commands 
```
source /opt/ros/noetic/setup.bash
```
### 3. Source-based installation
Currently source-based installation is provided. 
⚠️ These instructions assume that you are comfortable with ROS and the catkin build system. Please familiarize yourself using the [ROS](http://wiki.ros.org/ROS/Tutorials) and [catkin](http://wiki.ros.org/catkin/Tutorials) tutorials.

First of all, open a terminal and create an empty workspace: 
```
mkdir ~/tiago_public_ws
cd ~/tiago_public_ws
```
Then run the following instruction in order to download [tiago_public-noetic.rosinstall](https://raw.githubusercontent.com/pal-robotics/tiago_tutorials/noetic-devel/tiago_public-noetic.rosinstall) and to clone all the required repositories within the workspace:
```
wget https://raw.githubusercontent.com/pal-robotics/tiago_tutorials/noetic-devel/tiago_public-noetic.rosinstall
rosinstall src /opt/ros/noetic tiago_public-noetic.rosinstall
```
Then run this command to make sure that all dependencies are installed. 
```
sudo rosdep init
rosdep update
```
Then you may run the following instruction to make sure that all dependencies referenced in the workspace are installed 
```
rosdep install -y --from-paths src --ignore-src --rosdistro noetic --skip-keys "urdf_test omni_drive_controller orocos_kdl pal_filters libgazebo9-dev pal_usb_utils speed_limit_node camera_calibration_files pal_moveit_plugins pal_startup_msgs pal_local_joint_control pal_pcl_points_throttle_and_filter current_limit_controller hokuyo_node dynamixel_cpp pal_moveit_capabilities pal_pcl dynamic_footprint gravity_compensation_controller pal-orbbec-openni2 pal_loc_measure pal_map_manager ydlidar_ros_driver"
```
Then, you may proceed building the workspace: 
```
source /opt/ros/noetic/setup.bash
catkin build -DCATKIN_ENABLE_TESTING=0 -j $(expr `nproc` / 2)
```
Once you compiled all packages and source the environment **(source ~/tiago_public_ws/devel/setup.bash)** and it's all ready to go. 