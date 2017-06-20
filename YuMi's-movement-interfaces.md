Depending on what you want to use YuMi for, you may make use of one of the following movement interfaces:

1. **Trajectory control through RobotWebServices**: This interface has a bandwidth of about 10Hz. If you are interested only in driving YuMi arms to certain positions, it might be a good choice. Interface: actionlib. _Fully compatible with MoveIt!_

1. **Position control through EGM**: This interface has a bandwidth of nearly 100Hz _(250Hz according to ABB)_. If you are interested in driving YuMi arms to certain positions quickly, it might be a good choice. Interface: ROS control. _Fully compatible with MoveIt!_

1. **Velocity control through EGM**: This interface has a bandwidth of nearly 100Hz _(250Hz according to ABB)_. If you need velocity control to perform highly precise movements, it might be the best choice. Interface: ROS control. _Fully compatible with MoveIt!_