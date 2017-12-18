# Index
* [Starting the RAPID scripts (IMPORTANT)](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#starting-the-rapid-scripts-important)
* [Real robot nodes](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#real-robot-nodes)
  * [RWS interface](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#rws-interface)
  * [EGM interface](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#egm-interface)
    * [Trajectory velocity controllers](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#trajectory-velocity-controllers)
    * [Pure velocity controllers](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#pure-velocity-controllers)
* [Other relevant information](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#other-relevant-information)
  * [Re-starting the ROS nodes](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#re-starting-the-ros-nodes)
  * [Motion supervision](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#motion-supervision)
  * [Joint limits](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#joint-limits)
  * [KDL support](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#kdl-support)
  * [EGM diagnostic tools](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#egm-diagnostic-tools)

## Starting the RAPID scripts (IMPORTANT)
Everytime you power on the YuMi, or you close the YuMi ROS nodes running on your PC, you need to run the RAPID scripts again (they are Normal tasks inside the IRC5 controller due to safety reasons). 

To do that, press the following **physical buttons** on the FlexPendant:

1. Toggle the _Motors On_ on the FlexPendant by pressing the upper-right corner button that has three horizontal lines.

2. Toggle the _Auto_ mode on the FlexPendant by pressing the upper-right corner button that has two horizontal lines.

3. Move all the program pointers of the RAPID routines to main(), by pressing the upper-right corner button that has one centered horizontal line.

4. Press the Play button located in the bottom-right corner.

You should see and hear the grippers performing three movements: a full opening, a full closing, and then opening again up to 10cm. This is the **grippers calibration sequence**, and it is advisable to wait for it to finish before running the YuMi ROS nodes.

## Real robot nodes

In order to run the ROS nodes for YuMi, you need to connect an Ethernet cable from your computer, to the YuMi's XP23 port.

Depending on the type of interface installed on YuMi you have to run a different type of node, specified below.

### ABB driver interface

This interface allows position control of the joints by means of trajectory position controllers.

```
roslaunch yumi_support robot_interface.launch
```

**Note**: additional to this, the parameters ```MAX_NUM_JOINTS``` of ```industrial_core/simple_message/include/simple_message/joint_data.h``` must have a value of ```10```.


### EGM interface

**Important**: For using EGM, the computer that will run the ROS nodes to control YuMi needs to have the IP address ```192.168.125.50```. For setting the IP of the network interface connected to YuMi temporarily, you can use the command ifconfig, in the following way:

```
sudo ifconfig <interface_name> 192.168.125.50
```

Where <interface_name> is the name of the interface through which you are connecting to YuMi. You can find out the names of all interfaces by running the command ```ifconfig``` without any parameters in a terminal.

The EGM interface allows direct velocity control of the joints. You can use velocity controllers of any type, including those that translate position references to velocity references. By default, trajectory velocity and joint velocity controllers can be launched by default.

#### Trajectory velocity controllers

This controllers

```
roslaunch yumi_launch yumi_traj_vel_control.launch
```



#### Pure velocity controllers
```
roslaunch yumi_launch yumi_vel_control.launch
```


**Note**: additional to this, the parameters ```MAX_NUM_JOINTS``` of ```industrial_core/include/simple_message/joint_data.h``` must have a value of ```20```. This is already done if you clone the OrebroUniversity fork of industrial_core.


## Other relevant information

### Re-starting the ROS nodes
Everytime you power on the YuMi, or you close the YuMi ROS nodes running on your PC, you need to run the RAPID files again (they are Normal tasks inside the IRC5 controller due to safety reasons). To do this, follow the steps described in [Starting the RAPID scripts](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes#starting-the-rapid-scripts-important)

### Motion supervision
For safety reasons, YuMi has a motion supervision module loaded by default. Motion supervision is the name of a collection of functions for high sensitivity, model-based supervision of the robot. It contains the function for load supervision, jam supervision, and collision detection. Because the supervision is designed to be very sensitive it may trip if there are large process forces acting on the robot. (Source: [ABB Robotics](http://developercenter.robotstudio.com/BlobProxy/manuals/RapidIFDTechRefManual/doc109.html))

If motion supervision triggers, all RAPID tasks are stopped automatically, and you will need to **start again** the ROS nodes for YuMi.

### Joint limits
While controlling the YuMi arms you have to be aware of the joint limits (see the YuMi [URDF](https://github.com/kth-ros-pkg/yumi/blob/egm_modifications/yumi_description/urdf/yumi.xacro) or [Datasheet](https://github.com/YoshuaNava/rplfloor7_manuals/blob/master/ABB%20YuMi/ROBO0317_Yumi_print.pdf)). If you get really close to their values, motion supervision will be triggered, and all rapid tasks will be stopped. Most of the time you will need to turn the motors off, release [the joint brakes](https://raw.githubusercontent.com/YoshuaNava/rplfloor7_manuals/master/Misc/Images/ABB%20YuMi%20joint%20brakes.jpeg), and re-position the joints in such a way that they are far from their limits


### KDL support

### EGM diagnostic tools
If you want to gather information about EGM performance, you can do so by subscribing to the following topics:

```
/yumi/egm_control_period 
```
