# Welcome to the icclab_summit_xl wiki!

The repository has the base scripts for the summit_xl robot (from Robotnik) at ICCLab.
It allows for simulated and in-the-real work with the Robotnik Summit XL Steel robot.

## Model
  * The lidar scanners are [Scanse.io](http://scanse.io) ones but uses a Hokuyo UTM 30LX model but using a Scanse mesh.
  * Attached to the robotic base is a UR5 arm.

## Simulation
* The robot is configured with 2 lidar sensors that publish to one topic `laser/scan`.
* To launch the simulation: `roslaunch icclab_turtlebot irlab_sim_summit_xls_complete.launch`.

## In-The-Real (ITR)

* To launch the base in the real: `roslaunch icclab_turtlebot irlab_summit_xl_complete.launch`
  * To control the attached arm you will need to run this: `ROS_NAMESPACE=summit_xl roslaunch robotnik_ur5_moveit_config demo.launch`


* This launch file assumes two [Scanse LIDARs](http://scanse.io) attached. These LIDARs have static udev rules to correspond to `/dev/front_lidar` and `/dev/rear_lidar`.
  * To set the static names the following rules are set in the file `/etc/udev/rules.d/99-persistent-lidar-usb.rules`(note `ATTRS{serial}` is physical device-specific):
    * `SUBSYSTEM=="tty", ATTRS{serial}=="DM00LKUX", SYMLINK="front_lidar", GROUP="dialout", MODE="0666", OWNER="summit"`
    * `SUBSYSTEM=="tty", ATTRS{serial}=="DO004TUJ", SYMLINK="rear_lidar", GROUP="dialout", MODE="0666", OWNER="summit"`
* Each LIDAR's scan is a point cloud that is converted to a laser scan. Each LIDAR scan is published on to a separate topic (`/summit_xl/scan_front` and `/summit_xl/scan_rear` respectively). Note: If there are no subscribers to these topics, no messages will be seen upon them.