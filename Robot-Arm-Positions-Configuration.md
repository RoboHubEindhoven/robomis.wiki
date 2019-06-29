![](https://github.com/RoboHubEindhoven/robomis/blob/master/resources/img/robomis_rob_arm_pose.png)<br>

This configuration is use to set the robot arm to a list of desired positions. The resulting configuration can be saved as a YAML file and used by the package that controls the robot arm. Bellow are instructions on the various operations for this Configuration.<br>

## Creating a new Position:
 
1. Click on the Robot Arm Poses tab (Skip this part if you are already in this page).
2. Enter the pose name for example (look at the wallpaper above).
3. Select mode to register joint positions

 - Manual: to enter joints manually
 - Auto: To receive joint positions via the ROS Joint State topic.
4. Depending on the selected mode;
 - If manual is selcted inter the joint positions for J1 - J6.
 - If auto is selected, move the robot arm to the desired position, you will notice the application receives the joints automatically.<br>
 NB: In this mode the input field for Joints will be disabled to prevent user interference with poses received from the robot.
5. Click the **Add** button to add the joint pose to the list of poses.<br>

## Updating a Pose:

1. Follow step 1 - 4 of "Creating a new Position".
2. Select the pose from the **List** of poses, you want to update.
3. Click the **Update** button

## Removing a Pose:

1. Select a pose from the **List** of poses.
2. Click the **Remove** button

## Clearing the input fields:

Click the **Clear** button to clear all input fields. 
