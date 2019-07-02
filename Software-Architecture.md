The system software is designed with a high level of abstraction taken into account. bellow is a diagram to illustrate how this components interact with each other via interfaces.

![](https://github.com/RoboHubEindhoven/robomis/blob/master/resources/img/robomis_cd_v1.png)

## Mission Planner Comm

This component describes all the data-types and custom messages used to create custom missions. This component  is python and C++ compatible. Click [here](https://github.com/RoboHubEindhoven/mission_planner_comm) for more information on this component.

## Suii Configurations

This component contains all configuration files to be used by different packages.

## Configuration

This component is made up of a configuration and a config file handler class. The configuration class store list of configuration while the config file handler defines how configurations will be saved or loaded from a configuration file and the functionality of saving and loading files.

## Message Synchronization

The goal of this component is to store messages or data shared by the robomis node and main window. The robomis node and main window component have to provide a mutex for locking to avoid racing conditions and system crash.

## Robomis Node

This component comprises the ROS business logic implementation. It publishes and receive ROS messages. It runs on it's own thread independently of the main window.
 
## Main Window

This component consist of the business logic to control the user interface. It runs on it's own thread independently of the robomis node.