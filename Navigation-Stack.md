# Welcome to the Navigation Stack wiki!
This page gives useful information on the navigation stack that runs on Summit XL such as navigation modes, parameter descriptions, and debugging.

## Viewing Navigation with RViz
Launching the simulation launch files automatically brings up RViz with the navigation config. For ITR execute the following command to bring up RViz.
````
rviz -d ~/catkin_ws/src/icclab_summit_xl/rviz/irlab_summitxl.rviz
````

## Navigation Modes
**NOTE:** currently only differential driving works and has been tested properly in autonomous mode (velocity limits of planner seem to be too low for omni driving to be possible). The following parameter in ``teb_local_planner_steel_params.yaml`` determines the differential driving behavior: ``weight_kinematics_nh: 5000``. Also note the default argument ``omni:=true`` in ``irlab_summit_xl_complete.launch`` sets everything in the stack for omni-drive even though actual driving behavior is diff. The argument is left as motivation for proper omni driving to be implemented in the future.

**Arguments to irlab_summit_xl_complete.launch:** Below are all the possible navigation stack arguments that can be set. Their descriptions are given within the wiki.
````
        <arg name="teleop" default="false"/> 
        <arg name="launch_robot_localization" default="false"/>
        <arg name="omni" default="true"/> 
        <arg name="launch_move_base" default="false"/>
        <arg name="launch_gmapping" default="false"/>
        <arg name="launch_amcl_and_mapserver" default="false"/>
        <arg name="map_file" default="icclab/icclab_latest_map.yaml"/>
        <arg name="x_init_pose" default="0"/>
        <arg name="y_init_pose" default="0"/>
        <arg name="z_init_pose" default="0"/>
        <arg name="a_init_pose" default="0"/>
        <arg name="debug_mode" default="false"/>
        <arg name="slam" default="false"/>
`````
**Arguments to irlab_sim_summit_xls_complete.launch:**
````
        <!-- GAZEBO -->
        <arg name="ros_planar_move_plugin" default="true"/> <!-- disables gazebo ros_control plugin -->
        <arg name="gazebo_world" default="$(find icclab_summit_xl)/worlds/summit_xl_office.world"/>
        <arg name="gazebo_gui" default="true"/>

        <!-- NAV STACK PARAMS -->
        <arg name="launch_rviz_nav" default="false"/>
        <arg name="map_file_a" default="willow_garage/willow_garage.yaml"/>
        <arg name="localization_robot_a" default="false"/>
        <arg name="gmapping_robot_a" default="false"/>
        <arg name="move_base_robot_a" default="false"/>
        <arg name="amcl_and_mapserver_a" default="false"/>
        <arg name="slam" default="false"/>
`````


### Teleop
Run the following command to manually control the robot with a keyboard ([ROS wiki source](http://wiki.ros.org/teleop_twist_keyboard)).

ITR:
````
roslaunch icclab_summit_xl irlab_summit_xl_complete.launch teleop:=true 
````
### AMCL
Run the following command to drive the robot by sending navigation goals in a pre-built map using AMCL and map_server. 

Sim:
````
roslaunch icclab_summit_xl irlab_summit_xl_amcl.launch
````
* By default the world brought up is `worlds/summit_xl_office.world` specified by the `gazebo_world` argument (world is same as the willow garage)
* Set `gazebo_gui:=false` to disable the bring-up of the `gazebo_gui` node (decreases the computational load of gazebo)

ITR:
````
roslaunch icclab_summit_xl irlab_summit_xl_amcl.launch sim:=false
````
* By default the brought up map is `icclab/icclab_latest_map.yaml` specified by the `map_file` argument
* Maps are found and should be saved in the **icclab_summit_xl/maps** directory
* Optional arguments are `x_init_pose`, `y_init_pose`, `z_init_pose`, and `a_init_pose` which sets the initial pose of the robot on the map (can also be done with RViz **2D Pose Estimate** tool).

**NOTE:** AMCL only accepts LaserScan messages from a single topic and a single frame which is problematic with a 2-lidar setup. To solve this issue the `laserscan_multi_merger` node from [ira_laser_tools](https://github.com/iralabdisco/ira_laser_tools) is used to merge the laser scan topics to `scan_combined` and to the frame `summit_xl_base_link` (the [relay](http://wiki.ros.org/topic_tools/relay) ROS node is insufficient for this issue since it just 'relays' two topics to one topic).

### GMapping
Run the following command to do SLAM (Simultaneous Localization and Mapping) with GMapping. Maps should be saved in **icclab_summit_xl/maps**.

Sim:
````
roslaunch icclab_summit_xl irlab_summit_xl_gmapping.launch
````

* By default the world brought up is `worlds/summit_xl_office.world` specified by the `gazebo_world` argument (world is same as the willow garage)
* Set `gazebo_gui:=false` to disable the bring-up of the `gazebo_gui` node.

ITR:
````
roslaunch icclab_summit_xl irlab_summit_xl_gmapping.launch sim:=false
````
**NOTE:** Like AMCL, GMapping requires a single LaserScan topic + frame message so the `laserscan_multi_merger` node is again used here which also fixes the sweep lidar angle increment + GMapping [issue](https://github.com/scanse/sweep-ros/issues/14).

Saving map with [map_server](http://wiki.ros.org/map_server):
````
rosrun map_server map_saver map:=/summit_xl/map -f ~/catkin_ws/src/icclab_summit_xl/maps/icclab/map
````

### Cartographer
Cartographer is another SLAM algorithm (like GMapping) made by Google. The forked repository is [here](https://github.com/icclab/cartographer_ros) which contains [gathered notes](https://github.com/icclab/cartographer_ros/blob/master/docs/source/notes.rst) and useful information while experimenting with the cartographer.

Sim:
````
roslaunch icclab_summit_xl irlab_sim_summit_xls_complete.launch move_base_robot_a:=true launch_rviz_nav:=true slam:=true
ROS_NAMESPACE=summit_xl roslaunch cartographer_ros summit_xl_slam.launch use_sim_time:=true launch_rviz:=false
````

## Tuning/Debugging
**NOTE:** Tuning parameters should be done in a systematic and controlled way. It is crucial to start experimenting with the system defaults and then tune parameters individually according to needs. Documentation of parameters should be added as comments in configuration files.

**Effective way of tuning parameters:**
``rosrun rqt_reconfigure rqt_reconfigure``

**Changing Logger level:**
``rosrun rqt_logger_level rqt_logger_level``

**Good tuning guides:**
* Here is a very good [Navigation Tuning Guide](http://wiki.ros.org/navigation/Tutorials/Navigation%20Tuning%20Guide). Specifically look at the **Odometry** section which explains how to do sanity checks of the odometry performance.
![Screenshot of setup for Odometry sanity check](https://github.com/icclab/icclab_summit_xl/blob/master/docs/images/odometry_check.png)

* This is a good reference for tuning the [teb local planner](http://wiki.ros.org/teb_local_planner/Tutorials/Frequently%20Asked%20Questions)

* A MUST READ -> [ROS Navigation Tuning Guide](http://kaiyuzheng.me/documents/navguide.pdf)

**Costmap debug argument:** Add as an argument when bringing up robot `debug_mode:=true` which will publish voxel map. Click checkbox next to *Voxel Grid* topic in RViz to view markers. Example shown below.
````
@ROBOT:$ roslaunch icclab_summit_xl irlab_summit_xl_slam.launch debug_mode:=true
@REMOTE_PC:$ rviz -d ~/catkin_ws/src/icclab_summit_xl/rviz/irlab_summitxl.rviz
````
![Screenshot of voxel grid in rviz](https://github.com/icclab/icclab_summit_xl/blob/master/docs/images/voxel_grid_rviz.png)


## Fixed Issues
A [blog post](https://blog.zhaw.ch/icclab/configuring-the-ros-navigation-stack-on-a-new-robot/) was written to expand on the issues discussed below.
### laserscan_multi_merger node
_ISSUE:_ Node did not subscribe to LaserScan topics when it was in the same launch file as bring-up of sensors.

_SOLUTION:_ The ROS package [timed_roslaunch](http://wiki.ros.org/timed_roslaunch) is used to delay the bring-up of the laserscan_multi_merger node by 5 seconds which allows enough time for LaserScan topics to be published and ready to be subscribed by the laserscan_multi_merger node.

### Clearing 2D obstacle layer (`ObstacleLayer`) on costmap
_ISSUE:_ "Ghost obstacles" (as the online community likes to refer them as) are points on the costmap that indicate no-longer-existing obstacles. This issue was seen with the Scanse Sweep LIDARs.

_SOLUTION:_ The following parameters were modified:
* In `costmap_common_params.yaml` the parameter `inf_is_valid` was set to true (should be set for all sensors that return inf for invalid measurements)
   * `move_base/obstacle_2d_layer/scan_front/inf_is_valid true` 
   * `move_base/obstacle_2d_layer/scan_rear/inf_is_valid true`
* In `irlab_sweep2scan.launch` the parameter `range_max` was changed from 40.0 to 6.0
   * `pointcloud_to_laserscan_front/range_max 6.0`
   * `pointcloud_to_laserscan_rear/range_max 6.0`
* In `costmap_common_params.yaml` the parameter `raytrace_range` was set higher than the max valid measurement returned by the sensor
   * `move_base/obstacle_2d_layer/raytrace_range 6.1`

### Clearing 3D obstacle layer (`VoxelLayer`) on costmap
_ISSUE:_ The robot sometimes had an issue with clearing 3-D obstacles in the costmap specifically at short distances from the front depth camera. This distance was observed to hover around the camera's blind spot. 

_SOLUTION:_ Recovery behavior was setup such that it clears the `obstacle_3d_layer` whenever the planner fails to find a plan. This [commit](https://github.com/icclab/icclab_summit_xl/commit/ded4fcafacdbfb08c02fba20181bc8dc46b16b04) corresponds to the changes made. Below are screenshots of the solution working in simulation.

![](https://github.com/icclab/icclab_summit_xl/blob/master/docs/images/clearing_voxel_layer_1.png)
![](https://github.com/icclab/icclab_summit_xl/blob/master/docs/images/clearing_voxel_layer_2.png)
![](https://github.com/icclab/icclab_summit_xl/blob/master/docs/images/clearing_voxel_layer_3.png)

To further mitigate this issue, specifically when the planner does indeed find a valid plan, the [Spatio-Temporal Voxel Layer](http://wiki.ros.org/spatio_temporal_voxel_layer) was implemented to replace the default one. This improved voxel grid package has a `voxel_decay` parameter which clears voxels and hence costmap overtime. Commit [d4aae66](https://github.com/icclab/icclab_summit_xl/commit/5ddb9cedead7a779c12451467f1b3b3587836045) corresponds to the modifications made to incorporate this package.

### Planning in unknown areas
_ISSUE:_ Global planner was occasionally planning in unknown areas. 

_SOLUTION:_ The config file `global_planner_params.yaml` was added to `move_base.launch` to replace the default `Navfn` global planner with `GlobalPlanner`. The parameter `allow_unknown` was set to `false` and in `costmap_common_params.yaml` the parameter `track_unknown_space` was set to `true`. 

Another modification is the `obstacle_2d_layer` was removed from the global costmap due to the layer's high `raytrace_range` (set to properly clear 2D obstacles in local costmap) which was wrongly setting "unknown" space to "free".

### Planning retries when robot is stuck
_ISSUE:_ Planner would attempt to only find **one** plan before executing recovery behavior. Hence, the robot would give up finding a plan very quickly.

_SOLUTION_ The following commit [93eea82](https://github.com/icclab/icclab_summit_xl/commit/93eea82d67f4a3a4308f33254fa0a135acf5f0a8) solves the issue. The key parameters in the file `move_base_params.yaml` to tune to solve this issue are the following: `max_planning_retries`, `planner_frequency`, `planner_patience`, and `controller_patience`. Their descriptions are described in the [move_base wiki](http://wiki.ros.org/move_base).

## Unresolved Issues

### Rear Scanse LIDAR outputs few valid points 
The rear Scanse LIDAR mostly outputs `inf` values, hence very few valid data points. It should be replaced by another LDS-01 (the current sensor on the front).

### Omni-drive does not work
The parameter in `teb_local_planner_steel_params.yaml` determines the differential driving behavior: `weight_kinematics_nh: 5000`. Setting this parameter to a low value does not result in the robot exhibiting omni-drive behavior even though the teb planner is outputting omni-drive paths. Possible reasons are low velocity/acceleration limits.

### Merged scan does use data from front LIDAR
The `scan_combined` topic does not seem to include data from the front LIDAR even though the `laserscan_multi_merger` node is subscribed to the topic `scan_front`.

### Jerky driving
The physical robot is quite jerky while driving. One idea would be to reduce re-planning rate or to use better LIDAR sensors to get rid of non-existent points.

## Things to investigate

### Slam toolbox
https://github.com/SteveMacenski/slam_toolbox 