# Preliminaries
To run the RAPID modules loaded into YuMi, the following steps must be followed:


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

```
rosservice call ...
```


## ROS topic interface

```
rostopic pub ...
```


# Other relevant information

## Restarting EGM or RWS nodes

## Motion supervision

## Joint limits

## KDL

## EGM diagnostic tools