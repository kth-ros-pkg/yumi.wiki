## Basic YuMi tools and accessories

A number of accessories has been added to the URDF files. This means that they can be visualized in Rviz, used in simulations, and represent their real counterparts. These accessories are:


| Keyword       | Accesories           |
| ------------- |:-------------:|
| default      | None |
| AUTOMED      | Pedestal |
| FACT      | Pedestal, Kinect V2, Kinect base |



If you want to use them, just add the command ```yumi_setup:=<keyword>``` at the moment of starting the simulator or EGM control nodes.


For example:

```
roslaunch yumi_launch yumi_gazebo_traj_vel_control.launch yumi_setup:=FACT
```


## Mobile base


If you want to use the **Clearpath Ridgeback** mobile base with YuMi, there is a separate ROS package ([ridgeback_yumi](https://github.com/YoshuaNava/ridgeback_yumi)) that has been developed for that.