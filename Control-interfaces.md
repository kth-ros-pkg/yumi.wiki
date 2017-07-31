Depending on what you want to use YuMi for, you may make use of one of the following movement interfaces:

1. **Trajectory control through ABB Driver**: This interface has a bandwidth of about 10Hz**?**. If you are interested only in driving YuMi arms to certain positions, it might be a good choice. Interface: ROS control, through position JointTrajectoryControllers. _Fully compatible with MoveIt!_

2. **Trajectory control through RobotWebServices**: This interface has a bandwidth of about 10Hz. If you are interested only in driving YuMi arms to certain positions, it might be a good choice. Interface: ROS control, through position JointTrajectoryControllers. _Fully compatible with MoveIt!_

3. **Trajectory control through EGM**: This interface has a bandwidth of approximately 250Hz. If you are interested in driving YuMi arms to certain positions quickly and with high dexterity, it might be a good choice. Interface: ROS control, through velocity JointTrajectoryControllers. _Fully compatible with MoveIt!_

4. **Velocity control through EGM**: This interface has a bandwidth of approximately 250Hz. If you need direct joint velocity control to perform highly precise movements, it might be the best choice. Interface: ROS control, through JointVelocityControllers. _Not compatible with MoveIt!_