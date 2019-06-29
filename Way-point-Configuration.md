![](https://github.com/RoboHubEindhoven/robomis/blob/master/resources/img/robomis_waypoint_config.png)

This configuration can be used to set the way-points, you want the robot to carry out operations at.The resulting configuration can be saved as a YAML file and used by the packages that controls navigation and task organisation respectively. Bellow are instructions on the various operations for this Configuration.<br>

## Creating a new way-point:
 
1. Click on the Waypoints tab (Skip this part if you are already in this page).
2. On the Waypoints page Click on the **Waypoints** tab on the left of the **Service Area** tab (Skip this part if you are already in this page).
3. Select the way-point type from the combo box (look at the wallpaper above).<br>
 NB: Only 1 way-point of type Entrance, Conveyor Belt, Precision Platform and Exit can be added each to the **List** of way-points.
4. Select mode to register the way-point properties.

 - **Manual**: to enter way-points manually
 - **Auto**: To receive way-points via the ROS "/move_base/feedback" topic.
5. Depending on the selected mode;
 - If **manual** is selected, enter the way-point position and orientation properties in their receptive fields. 
 - If **auto** is selected, move the robot with rviz or a tele-operation application to the desired way-point, you will notice the application receives the way-point automatically.<br>
 NB: In this mode the input field for position and orientation will be read only to prevent user interference with data received from the robot.
6. Click the **Way-point Marker Scan** checkbox if you want the robot to validate the way-point by visual scan.
5. Click the **Add** button to add the way-point to the **List** of way-points.<br>

## Updating a way-point:

1. Follow step 1 - 6 of "Creating a new way-point".
2. Select the way-point from the **List** of way-points, you want to update.
3. Click the **Update** button

## Removing a way-point:

1. Select a way-point from the **List** of way-points.
2. Click the **Remove** button

## Clearing the input fields:

Click the **Clear** button to clear all input fields. 
