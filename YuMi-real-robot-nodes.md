# Preliminaries
To run the RAPID modules loaded into YuMi, follow these steps:

# Gripper IDs

* **Left gripper**: 1
* **Right gripper**: 2


# Real robot node

Depending on the type of interface installed on YuMi you have to run a different type of node, specified below.

## RWS interface

This interface allows position control of the joints by means of trajectory position controllers.

```
roslaunch yumi_support robot_interface.launch
```

Note: additional to this, the simple_message definition of industrial_core must be modified, to have a maximum number of joints equal to 10.


## EGM interface

This interface allows position or velocity control of the joints.

### Trajectory velocity controllers
```
roslaunch yumi_launch yumi_traj_vel_control.launch
```



### Pure velocity controllers
```
roslaunch yumi_launch yumi_vel_control.launch
```



# Grippers control

Currently, YuMi only allows very simple control of the grippers, such that they can only perform two actions: open (grasp) or close (release).


## ROS service interface

### Direct service calls

To **open** the left gripper:

```
rosservice call /yumi/yumi_gripper/release_grasp "gripper_id: 1"
```

To **open** the right gripper:

```
rosservice call /yumi/yumi_gripper/release_grasp "gripper_id: 2"
```

To **close** the left gripper:

```
rosservice call /yumi/yumi_gripper/release_grasp "gripper_id: 1"
```

To **close** the right gripper:

```
rosservice call /yumi/yumi_gripper/release_grasp "gripper_id: 2"
```


### Python calls

## ROS topic interface

```
rostopic pub ...
```


# Other relevant information

## Starting / Re-starting the ROS nodes
Everytime you power on the YuMi, or you close the YuMi ROS nodes running on your PC, you need to run the RAPID files again (they are Normal tasks inside the IRC5 controller due to safety reasons). To do that, follow these steps:

**1** Toggle the _Motors On_ on the FlexPendant by pressing the upper-right corner button that has three horizontal lines.
**2** Toggle the _Auto_ mode on the FlexPendant by pressing the upper-right corner button that has two horizontal lines.
**3** Move all the program pointers of the RAPID routines to main(), by pressing the upper-right corner button that has one centered horizontal line.

## Motion supervision
For safety reasons, YuMi has the motion supervision loaded by default.

## Joint limits

## KDL

## EGM diagnostic tools