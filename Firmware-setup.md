# Externally Guided Motion (EGM)

|          Task          |    TYPE    | Trust Level | Use Mechanical Unit Group |
|:----------------------:|:----------:|:-----------:|:-------------------------:|
|  ROS_MotionServer_Left | SEMISTATIC |   SysStop   |           rob_l           |
| ROS_MotionServer_Right | SEMISTATIC |   SysStop   |           rob_r           |
|  ROS_StateServer_Left  | SEMISTATIC |  No Safety  |           rob_l           |
|  ROS_StateServer_Right | SEMISTATIC |  No Safety  |           rob_r           |



|                     File                     |          Task          | All Tasks |
| -------------------------------------------- |:----------------------:|:---------:|
| HOME:/ROS/ROS_motionServer_left_gripper.mod  |  ROS_MotionServer_Left |           |
| HOME:/ROS/ROS_motionServer_right_gripper.mod | ROS_MotionServer_Right |           |
| HOME:/ROS/ROS_stateServer_left_gripper.mod   |  ROS_StateServer_Left  |           |
| HOME:/ROS/ROS_stateServer_right_gripper.mod  |  ROS_StateServer_Right |           |
| HOME:/ROS/ROS_motion_left_gripper.mod        |          ROB_L         |           |
| HOME:/ROS/ROS_motion_right_gripper.mod       |          ROB_R         |           |
| HOME:/ROS/HandDriver_left.sys                |          ROB_L         |           |
| HOME:/ROS/HandDriver_right.sys               |          ROB_R         |           |
| HOME:/ROS/ROS_common.sys                     |                        |    Yes    |
| HOME:/ROS/ROS_messages.sys                   |                        |    Yes    |
| HOME:/ROS/ROS_socket.sys                     |                        |    Yes    |


# RobotWare Services (Position control)



## Other Relevant Information Regarding YuMi

**_Enabling Motors_**
Occasionlly when YuMi is started up, the motors will be set to an off state. To turn the motors on, click the quick access menu button located at the bottom left of the TouchPendant screen. This will open a sidebar on the right of the screen. Click the top-most button (looks likean outlined YuMi) to pull up the _Operator Panel_. Under the text _Motor On/Off_, click the on _On_ button to turn the motors on. From this menu, the operator modecan be changed between automatic and manual mode as described in the section below.

**_Common Errors on the FlexPendant_**  
Below is a common error that appears on the FlexPendant. This is a common issue with YuMi robots that may come up when turning on or retting the controller. This is normal, in most cases this error doesn't affect the robot. Be sure to acknowledge the message each time it appears.

When YuMi first attempts to communicate with the grippers, the connections gets dropped. YuMi quickly re-establishes this connections which is why this error doesn't affect the robot in most cases.

```
Event Message 71367
No communication with I/O device

Description
During Start-up no communication was established ...
...
```

**_Comments on Creating and Restoring from Backups_**

Whenever major changes are going to be done to the YuMi system (adding/deleting large amounts of code, changing system configurations, etc), be sure to create a system backup before going ahead and making the modifications. It is advised to create a system backup after setting up the controller using the instructions above. Instructions for creating and restoring from system backups is shown below.

**_Creating a System Backup_**

1. Request Write Access from YuMi (more information below)
2. Click the Grant button in the popup window on the FlexPendant screen
3. Click the Backup drop down menu, then click Create Backup... (more information below)
4. **_Optional_** Change the name of the backup file and ensure the file is in the desired directory
5. Click OK and the system backup will be created

__Part 1__ - _Controller Tab > Access Group > Request Write Access_  
__Part 3__ - _Controller Tab > Controller Tools > Backup Dropdown Menu > Create Backup..._

**_Restoring from a System Backup_**

1. Request Write Access from YuMi (more information below)
2. Click the Grant button in the popup window on the FlexPendant screen
3. Click the Backup drop down menu, then click Restore Backup... (more information below)
4. Click the "..." button on the right side of the window then Browse Files System...
5. Click the folder of the system backup file then click Select Folder
6. Click OK and YuMi will restart its system with configurations from backup folder

__Part 1__ - _Controller Tab > Access Group > Request Write Access_  
__Part 3__ - _Controller Tab > Controller Tools > Backup Dropdown Menu > Restore Backup..._



## Credits
This setup guide is inspired on the one from the ETH-Zurich yumi repository.
