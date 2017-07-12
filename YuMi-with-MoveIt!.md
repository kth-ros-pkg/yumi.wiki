## MoveGroups

YuMi can be manipulated using its **left arm**, **right arm**, or **both arms** (simultaneous motion). To change the current planning group, click the planning group drop down arrow, and choose the desired planning group.



## Motion Planning user interface in Rviz
To run the MoveIt! server for YuMi, first set up either the Gazebo simulator, or the connection to the real robot. (See [real robot nodes](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-real-robot-nodes) and [simulator nodes](https://github.com/kth-ros-pkg/yumi/wiki/YuMi-simulator-nodes))


```
roslaunch yumi_moveit_config demo_online.launch
```




## Python interface

For an example that describes how to use the MoveIt! Python interface, check the file ```test_moveit.py``` located in the folder ```yumi/yumi_test_controllers/scripts/test_moveit.py```:


To execute the aforementioned script, run the YuMi real/simulator node, and the yumi_moveit_config demo_online launch file. Then, run the following command in a terminal:

```
rosrun yumi_test_controllers test_moveit.py
```


