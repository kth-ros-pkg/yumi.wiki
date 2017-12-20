## EGM-specific setup

For using EGM, the computer that will run the ROS nodes to control YuMi needs to have the IP address ```192.168.125.50```. For setting the IP of the network interface connected to YuMi temporarily, you can use the command ifconfig, in the following way:

```
sudo ifconfig <interface_name> 192.168.125.50
```

Where <interface_name> is the name of the interface through which you are connecting to YuMi. You can find out the names of all interfaces by running the command ```ifconfig``` without any parameters in a terminal.


In addition to your PC IP address, the parameters ```MAX_NUM_JOINTS``` of ```industrial_core/include/simple_message/joint_data.h``` must have a value of ```20```. This is already done if you clone the OrebroUniversity fork of industrial_core.
