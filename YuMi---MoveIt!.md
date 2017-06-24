To run the MoveIt! server for YuMi, first set up either the Gazebo simulator, or the connection to the real robot. (See ____ and ____)


Then, run the following command in a terminal:


```
roslaunch yumi_moveit_config demo_online.launch
```


At this point, you can either use the Motion Planning user interface in Rviz, or test the Python interface, by running the following script:

```
rosrun yumi_test_controllers test_moveit.py
```