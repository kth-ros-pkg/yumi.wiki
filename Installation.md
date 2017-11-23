# Index

* [Dependencies](https://github.com/kth-ros-pkg/yumi/wiki/Installation#dependencies)
* [Create the YuMi ROS Workspace](https://github.com/kth-ros-pkg/yumi/wiki/Installation#create-the-yumi-ros-workspace)
* [Clone the YuMi ROS packages](https://github.com/kth-ros-pkg/yumi/wiki/Installation#clone-the-yumi-ros-packages)
* [Build everything](https://github.com/kth-ros-pkg/yumi/wiki/Installation#build-everything)
* [Checkout recent changes in the yumi package](https://github.com/kth-ros-pkg/yumi/wiki/Installation#checkout-recent-changes-in-the-yumi-package)

# Dependencies

We have tested this package with **Ubuntu 16.04 64 bits** and **ROS Kinetic Kame**.


To install the dependencies for this package run the following commands in a terminal:

```
sudo apt-get install \
        python-pip \
        protobuf-compiler \
        protobuf-c-compiler \
        ros-kinetic-assimp-devel \
        ros-kinetic-control-toolbox \
        ros-kinetic-controller-interface \
        ros-kinetic-controller-manager \
        ros-kinetic-effort-controllers \
        ros-kinetic-force-torque-sensor-controller \
        ros-kinetic-gazebo-ros-control \
        ros-kinetic-joint-limits-interface \
        ros-kinetic-joint-state-publisher \
        ros-kinetic-joint-state-controller \
        ros-kinetic-joint-trajectory-controller \
        ros-kinetic-moveit-commander \
        ros-kinetic-moveit-core \
        ros-kinetic-moveit-planners \
        ros-kinetic-moveit-ros-move-group \
        ros-kinetic-moveit-ros-planning \
        ros-kinetic-moveit-ros-visualization \
        ros-kinetic-moveit-simple-controller-manager \
        ros-kinetic-position-controllers \
        ros-kinetic-rqt-joint-trajectory-controller \
        ros-kinetic-transmission-interface \
        ros-kinetic-velocity-controllers 
```


```
sudo pip install pyftpdlib
sudo pip install --upgrade pyassimp
```

# Create the YuMi ROS Workspace


```
mkdir -p yumi_depends_ws/src
cd yumi_depends_ws/src
catkin_init_workspace
cd ..
catkin_make
echo "export YUMI_WS='$(pwd)'" >> ~/.bashrc
echo "source $(pwd)/devel/setup.bash" >> ~/.bashrc
```


# Clone the YuMi ROS packages

```
bash
cd $YUMI_WS/src
git clone https://github.com/OrebroUniversity/industrial_core.git
sed -i '4 i add_compile_options(-std=c++11)' industrial_core/industrial_trajectory_filters/CMakeLists.txt
git clone https://github.com/ros-industrial/abb.git
rm -rf abb/abb_irb4400_support abb/abb_resources
git clone git@gits-15.sys.kth.se:RPL-Internal/abb_experimental.git  ## You need to set up your KTH-git public key first
git clone https://github.com/kth-ros-pkg/yumi.git
```

We regularly maintain a number of branches that contain particular features for projects within our lab. These are:


|        Branch name       |    Description    |    Features/Add-ons   |
|:------------------------:|:-----------------:|:---------------------:|
|  egm_modifications       | Bleeding edge support |  RWS + EGM + gripper cameras + grippers  |
|  optodaq_sensors         | Optoforce F/T sensors  |  F/T sensors embedded in RobotHW interface and URDF |
|  project/AUTOMED         |  ---    |   Aluminium pedestal   |
|  project/FACT            | SSF FACT project  |  Kinect, aluminium pedestal, custom URDF  |


If you want to checkout a specific branch, run:

```
cd $YUMI_WS/src/yumi
git checkout origin/<branch_name>       ## Replace <branch_name> with the branch you want to checkout
```

IMPORTANT: if you want to use the *Optoforce 6 axis Force/Torque sensors* you'll need to check out the YuMi branch '''optodaq_sensors''' and clone other repositories that contain the sensor drivers. For cloning the sensor dependencies, run:

```
cd $YUMI_WS/src
git clone https://github.com/kth-ros-pkg/optoforce.git
git clone https://github.com/kth-ros-pkg/optoforce_ros.git
git clone https://github.com/kth-ros-pkg/etherdaq_ros.git
git clone https://github.com/YoshuaNava/force_torque_tools.git
```



# Build everything

```
bash
cd $YUMI_WS
catkin_make -DCMAKE_BUILD_TYPE=Release
```



# Checkout recent changes in the yumi package

**Warning**: this will erase any changes you have made to the original yumi package. Hence, save any changes made to the repo before running the commands shown below.


```
cd $YUMI_WS
rm -rf build/ devel/
cd src/
rm -rf yumi
git clone https://github.com/kth-ros-pkg/yumi.git
cd yumi
git checkout origin/<branch_name>
cd $YUMI_WS
catkin_make -DCMAKE_BUILD_TYPE=Release
```