# Gazebo

It is possible to simulate YuMi in Gazebo, employing the same ROS control interface for the joints as the real robot. To load a simulated YuMi, run the commands shown at the bottom of this page.

**Important**: In all cases an **effort controller for the grippers** will be loaded. It must be noted, however, that the real robot grippers do not allow such type of fine-grained control yet.


## Position trajectory control of joints

```
roslaunch yumi_launch yumi_gazebo_traj_pos_control.launch
```

## Velocity trajectory control of joints

```
roslaunch yumi_launch yumi_gazebo_traj_vel_control.launch
```

## Direct velocity control of joints

```
roslaunch yumi_launch yumi_gazebo_vel_control.launch
```

