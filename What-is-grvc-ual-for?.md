UAL stands for UAV Abstraction Layer. **grvc-ual** provides a set of tools to simplify the use of different autopilots without the need of knowing the specifics of each one. All these tools are to be used with [ROS](http://www.ros.org/).

**grvc-ual** repository has 4 ROS packages:

* **px4_bringup** - Scripts and configurations to easily run connections with PX4 autopilots through [mavros](http://wiki.ros.org/mavros) and simulations with multiple UAVs.

* **robots_description** - Gazebo models and PX4 config files for simulation with SITL (Software In The Loop).

* **ual_teleop** - Scripts for controlling the UAL with a gamepad.

* **uav_abstraction_layer** - The actual UAL. It contains the code that communicates with the autopilots.
