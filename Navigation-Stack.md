# Navigation Stack
This page gives useful information on the navigation stack that runs on Summit XL such as navigation modes, parameter descriptions, and debugging.

## Navigation Modes
### Teleop
Run the following command to manually control the robot with a keyboard ([ROS wiki source](http://wiki.ros.org/teleop_twist_keyboard)).
````
ROS_NAMESPACE=summit_xl rosrun teleop_twist_keyboard teleop_twist_keyboard.py
````
### AMCL
Run the following command to drive the robot by sending navigation goals in a pre-built map using AMCL and map_server
````
roslaunch icclab_summit_xl irlab_summit_xl_complete.launch launch_amcl_and_mapserver:=true map_file:=icclab/icclab_latest_map.yaml
````

## Debugging
* Here is a very good [Navigation Tuning Guide](http://wiki.ros.org/navigation/Tutorials/Navigation%20Tuning%20Guide)
* Add as an argument when bringing up robot `debug_mode:=true` which will publish voxel map


