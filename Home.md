Welcome to the Robot Mission Station wiki!

![](https://github.com/RoboHubEindhoven/robomis/blob/master/resources/img/robomis_mission_overview.png)

The robomis package, containing the GUI application, was developed in C++ and QT using the ROS Qt Creator Plug-in from ROS-Industrial. robomis stands for Robot Mission Station. This application can be use to perform the following operations;
* Set robot mission configurations like waypoints, service-area properties etc...
* Monitor robot mission status like current task properties etc...<br/> 

One good thing about this package is that, the GUI is completely independent from the ROS node. Both of them run on separate threads and exchange messages through a shared Message Keeper, as long as they pass their synchronization mechanism to the Message Keeper to prevent race conditions.

If you want to know how to get the package running, visit the [README](https://github.com/RoboHubEindhoven/robomis/blob/master/README.md).

To get more detail information about the package, click one of the links on left side bar