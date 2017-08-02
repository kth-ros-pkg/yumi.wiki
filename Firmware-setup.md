# Index
* [Updating YuMi Software and Firmware](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#updating-yumi-software-and-firmware)
* [Manual firmware setup](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#updating-yumi/wifi/Firmware-setup#manual-firmware-setup)
  * [How to add tasks to the YuMi controller](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#how-to-add-tasks-to-the-yumi-controller)
  * [How to add modules to tasks](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#how-to-add-modules-to-tasks)
  * [Movement interfaces](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#movement-interfaces) 
    * Externally Guided Motion (EGM) - Velocity control of joints
    * Robot Web Services (RWS) - Position control of joints
  * [Other Relevant Information](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#other-relevant-information)
  * [Credits](https://github.com/kth-ros-pkg/yumi/wiki/Firmware-setup#credits)

# Updating YuMi Software and Firmware

To make sure the steps below will work properly, you need to check that the most up to date software has been loaded onto YuMi and the Smart Gripper package has been added as well. The steps to check this is listed below.

1. Turn on YuMi and wait for the home screen to come up on the FlexPendant
2. Connect YuMi to your computer using an Ethernet cable from the XP23 Service Port
3. Open RobotStudio 6.0 or newer
4. Click Online, then click Add Controller
5. In the "Remote Controller" box, type: _192.168.125.1_
6. Click Add, controller should appear above
7. Click the controller, then click OK
8. Request Write Access from YuMi (more information below)
9. Click the Grant button in the popup window on the FlexPendant screen

__Part 8__ - _Controller Tab > Access Group > Request Write Access_

Now your computer running RobotStudio now has access to the YuMi controller. First you will need to check which software version is installed and install the Smart Gripper add-on package if you have not done so yet. To do this, do the following.

1. Go to the _Add-In_s tab found at the top of the RobotStudio window
2. Click the _RobotWare_ button if it is not currently displaying
3. Check which version is installed and make sure it is the newest version __*__
4. Then click the _RobotWare Add-Ins_ button and find the _SmartGripper_ package
5. If the SmartGripper package is not installed, then install it
6. Go to the _Controller_ tab
7. Click the _Installation Manager_ button in the _Configuration_ button group
8. In the new window, make sure the _Network_ tab is active and double click controller in the list
9. Click next on the bottom right of the window
10. The RobotWare and SmartGripper need to be added in this window
11. To add the packages, click _Add..._ and add both the RobotWare and SmartGripper packages
12. Once this is done, all the neccessary packages have been installed then click _Next_
13. A license should be dispalyed in the current window, click _Next_ again
14. The following controller options need to be enabled:
  * PC Interface (616-1) found at: _System Options > Communication > PC Interface_
  * Multitasking (623-1) found at: _System Options > Engineering Tools > Multitasking_ __**__
15. Once this is done, click _Next_ then _Apply_

__\* Part 3__ - This repo was made based on the RobotWare version 6.03.02    
__\*\* Part 14b__ - This option should be enabled by default since YuMi has two arms that collaborate

YuMi should now have the required software, packages, and controller settings neccessary to communicate with an external computer.


# Manual firmware setup

## How to add tasks to the YuMi controller

## How to add modules to tasks

## Movement interfaces 

### Externally Guided Motion (EGM) - Velocity control of joints

For setting up the EGM interface, you need to create the following set of tasks:

|          Task          |    TYPE    | Trust Level | Use Mechanical Unit Group |
|:----------------------:|:----------:|:-----------:|:-------------------------:|
|  T_ROB_L               | NORMAL     |   SysFail   |           rob_l           |
|  T_ROB_R               | NORMAL     |   SysFail   |           rob_r           |
|  T_GRIP_State          | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion         | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion_L       | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion_R       | NORMAL     |   SysFail   |                           |
|  T_CAMERA              | NORMAL     |   SysFail   |                           |


After creating the tasks shown in the table above, restart the YuMi via the FlexPendant. When it finishes restarting, open RobotStudio, and add the following scripts (all of them located at yumi_hw/rapid/) to each of the tasks specified:

|                     File                     |          Tasks         |          
| -------------------------------------------- |:----------------------:|
| EGM/TRobEGM.mod                              |  T_ROB_L, T_ROB_R |
| EGM/TRobMain.mod                             |  T_ROB_L, T_ROB_R |
| EGM/TRobSynchronization.sys                  |  T_ROB_L, T_ROB_R |
| EGM/TRobSG.sys                               |  T_ROB_L, T_ROB_R |
| RWS/ROS_common.sys                           |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| RWS/ROS_messages.sys                         |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| RWS/ROS_socket.sys                           |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/Gripper_motionServer.mod            |  T_GRIP_Motion         |
| Grippers/Gripper_stateServer.mod             |  T_GRIP_State          |
| Grippers/GripperMotion_left.mod              |  T_GRIP_Motion_L       |
| Grippers/HandDriver_left.sys                 |  T_GRIP_Motion_L       |
| Grippers/GripperMotion_right.mod             |  T_GRIP_Motion_R       |
| Grippers/HandDriver_right.sys                |  T_GRIP_Motion_R       |
| EGM/TCameraMain.mod                          |  T_CAMERA         |

### RobotWare Services (RWS) - Position control of joints


|          Task          |    TYPE    | Trust Level | Use Mechanical Unit Group |
|:----------------------:|:----------:|:-----------:|:-------------------------:|
|  T_ROB_L               | NORMAL     |   SysFail   |           rob_l           |
|  T_ROB_R               | NORMAL     |   SysFail   |           rob_r           |
|  ROS_MotionServer_L    | NORMAL     |   SysFail   |                           |
|  ROS_StateServer_L     | NORMAL     |   SysFail   |                           |
|  ROS_MotionServer_R    | NORMAL     |   SysFail   |                           |
|  ROS_StateServer_R     | NORMAL     |   SysFail   |                           |
|  T_GRIP_State          | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion         | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion_L       | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion_R       | NORMAL     |   SysFail   |                           |
|  T_CAMERA              | NORMAL     |   SysFail   |                           |


After creating the tasks shown in the table above, restart the YuMi via the FlexPendant. When it finishes restarting, open RobotStudio, and add the following scripts (all of them located at yumi_hw/rapid/) to each of the tasks specified:

|                     File                     |          Tasks         |          
| -------------------------------------------- |:----------------------:|
| RWS/ROS_motion_left.mod                      |  T_ROB_L |
| RWS/ROS_motion_right.mod                     |  T_ROB_R |
| RWS/ROS_motionServer_left.mod                |  ROS_MotionServer_L |
| RWS/ROS_motionServer_right.mod               |  ROS_MotionServer_R |
| RWS/ROS_stateServer_left.mod                |  ROS_StateServer_L |
| RWS/ROS_stateServer_right.mod               |  ROS_StateServer_R |
| RWS/ROS_common.sys             |  ROS_MotionServer_L, ROS_MotionServer_R, ROS_StateServer_L, ROS_StateServer_R, T_ROB_L, T_ROB_R |
| RWS/ROS_messages.sys           |  ROS_MotionServer_L, ROS_MotionServer_R, ROS_StateServer_L, ROS_StateServer_R, T_ROB_L, T_ROB_R |
| RWS/ROS_socket.sys             |  ROS_MotionServer_L, ROS_MotionServer_R, ROS_StateServer_L, ROS_StateServer_R, T_ROB_L, T_ROB_R |
| Grippers/ROS_common.sys                      |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/ROS_messages.sys                    |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/ROS_socket.sys                      |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/Gripper_motionServer.mod            |  T_GRIP_Motion         |
| Grippers/Gripper_stateServer.mod             |  T_GRIP_State          |
| Grippers/GripperMotion_left.mod              |  T_GRIP_Motion_L       |
| Grippers/HandDriver_left.sys                 |  T_GRIP_Motion_L       |
| Grippers/GripperMotion_right.mod             |  T_GRIP_Motion_R       |
| Grippers/HandDriver_right.sys                |  T_GRIP_Motion_R       |
| EGM/TCameraMain.mod                          |  T_CAMERA         |


### ABB Driver - Position control of joints


|          Task          |    TYPE    | Trust Level | Use Mechanical Unit Group |
|:----------------------:|:----------:|:-----------:|:-------------------------:|
|  T_ROB_L               | NORMAL     |   SysFail   |           rob_l           |
|  T_ROB_R               | NORMAL     |   SysFail   |           rob_r           |
|  ROS_MotionServer_L    | NORMAL     |   SysFail   |                           |
|  ROS_StateServer_L     | NORMAL     |   SysFail   |                           |
|  ROS_MotionServer_R    | NORMAL     |   SysFail   |                           |
|  ROS_StateServer_R     | NORMAL     |   SysFail   |                           |
|  T_GRIP_State          | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion         | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion_L       | NORMAL     |   SysFail   |                           |
|  T_GRIP_Motion_R       | NORMAL     |   SysFail   |                           |
|  T_CAMERA              | NORMAL     |   SysFail   |                           |


After creating the tasks shown in the table above, restart the YuMi via the FlexPendant. When it finishes restarting, open RobotStudio, and add the following scripts (all of them located at yumi_hw/rapid/) to each of the tasks specified:

|                     File                     |          Tasks         |          
| -------------------------------------------- |:----------------------:|
| RWS/ROS_motion_left.mod                      |  T_ROB_L |
| RWS/ROS_motion_right.mod                     |  T_ROB_R |
| RWS/ROS_motionServer_left.mod                |  ROS_MotionServer_L |
| RWS/ROS_motionServer_right.mod               |  ROS_MotionServer_R |
| RWS/ROS_stateServer_left.mod                |  ROS_StateServer_L |
| RWS/ROS_stateServer_right.mod               |  ROS_StateServer_R |
| RWS/ROS_common.sys             |  ROS_MotionServer_L, ROS_MotionServer_R, ROS_StateServer_L, ROS_StateServer_R, T_ROB_L, T_ROB_R |
| RWS/ROS_messages.sys           |  ROS_MotionServer_L, ROS_MotionServer_R, ROS_StateServer_L, ROS_StateServer_R, T_ROB_L, T_ROB_R |
| RWS/ROS_socket.sys             |  ROS_MotionServer_L, ROS_MotionServer_R, ROS_StateServer_L, ROS_StateServer_R, T_ROB_L, T_ROB_R |
| Grippers/ROS_common.sys                      |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/ROS_messages.sys                    |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/ROS_socket.sys                      |  T_GRIP_State, T_GRIP_Motion, T_GRIP_Motion_L, T_GRIP_Motion_R |
| Grippers/Gripper_motionServer.mod            |  T_GRIP_Motion         |
| Grippers/Gripper_stateServer.mod             |  T_GRIP_State          |
| Grippers/GripperMotion_left.mod              |  T_GRIP_Motion_L       |
| Grippers/HandDriver_left.sys                 |  T_GRIP_Motion_L       |
| Grippers/GripperMotion_right.mod             |  T_GRIP_Motion_R       |
| Grippers/HandDriver_right.sys                |  T_GRIP_Motion_R       |
| EGM/TCameraMain.mod                          |  T_CAMERA         |



# Other Relevant Information

**_Enabling Motors_**

Occasionally, when YuMi is started up, the motors will be set to an off state. To turn the motors on, click the quick access menu button located at the bottom left of the TouchPendant screen. This will open a sidebar on the right of the screen. Click the top-most button (looks likean outlined YuMi) to pull up the _Operator Panel_. Under the text _Motor On/Off_, click the on _On_ button to turn the motors on. From this menu, the operator mode can be changed between automatic and manual mode as described in the section below.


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



# Credits
This guide is inspired on [the one from the ETH-Zurich yumi repository](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi-in-RobotStudio) 