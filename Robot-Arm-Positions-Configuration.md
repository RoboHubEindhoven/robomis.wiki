![](https://github.com/RoboHubEindhoven/robomis/blob/master/resources/img/robomis_rob_arm_pose.png)<br>

This configuration is use to set the robot arm to a list of desired positions. The resulting configuration can be saved as a YAML file and used by the package that controls the robot arm. Bellow are instructions on the various operations for this Configuration.<br>

## Creating a new Position:
 
1. Click on the Robot Arm Poses tab (Skip this part if you are already in this page).
2. Enter the pose name for example (look at the wallpaper above).
3. Select mode to register joint positions
 &nbsp - Manual: to enter joints manually
 &nbsp - Auto: To receive joint positions via the ROS Joint State topic.
4. Depending on the selected mode;
 &nbsp - If manual is selcted inter the joint positions for J1 - J6.
 &nbsp - If auto is selected, move the robot arm to the desired position, you will notice the application receives the joints automatically.<br>
 NB: In this mode the input field for Joints will be disabled to prevent user interference with poses received from the robot.
5. Click the Add button to add the joint pose to the list of poses.
