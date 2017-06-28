# How to export YuMi's URDF from the xacro files

## First method
Run any of the launch files of yumi_launch. Then, in another terminal run 

```
rosrun urdfdom_py display_urdf > yumi_full.urdf
```

## Second method

Run the following commands in a terminal:

```
cd $YUMI_WS/src/yumi/yumi_description/urdf/
rosrun xacro xacro yumi.urdf.xacro arms_interface:=VelocityJointInterface grippers_interface:=EffortJoinInterface -o yumi_full.urdf
```


# How to obtain a tree representation of YuMi kinematic chain:

Go to the location of the YuMi URDF file you obtained before, and run this command:

```
urdf_to_graphiz yumi_full.urdf
```

A file called "yumi.pdf" should be created after that. It contains the kinematic chain of YuMi.
