## Common to all interfaces
The first thing that you should do to be able to control YuMi, is to connect an Ethernet cable from your computer, to the robot's **XP23 port**.

## EGM-specific setup

For using EGM, the computer that will run the ROS nodes to control YuMi needs to have the IP address ```192.168.125.50```. For setting the IP of the network interface connected to YuMi temporarily, you can use the command ifconfig, in the following way:

```
sudo ifconfig <interface_name> 192.168.125.50
```

Where <interface_name> is the name of the interface through which you are connecting to YuMi. You can find out the names of all interfaces by running the command ```ifconfig``` without any parameters in a terminal.

