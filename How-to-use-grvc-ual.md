**grvc-ual** allows you to control multiple UAVs in real or simulated experiments without prior knowledge of the specific autopilot. There are some examples that you can run for testing the repo, and you can use the code of these examples to build your own apps using **grvc-ual**.

There are different ways of using and interfacing with UAL, explained [here](https://github.com/grvcTeam/grvc-ual/wiki/UAL-interfaces).

## Launch files ##

 * [test_simulate.launch](https://github.com/grvcTeam/grvc-ual/blob/master/px4_bringup/launch/test_simulate.launch): launches up to 3 UAVs in _PX4 SITL_ simulation. UAVs can be controlled via [mavros](http://wiki.ros.org/mavros) interface.

    `$ roslaunch px4_bringup test_simulate.launch`

 * [test_server.launch](https://github.com/grvcTeam/grvc-ual/blob/master/uav_abstraction_layer/launch/test_server.launch): launches up to 3 UAVs in _PX4 SITL_ simulation with UAL server. UAVs can be also controlled through the ROS services provided by UAL server (take_off, land, go_to_waypoint, set_pose, set_velocity).

    `$ roslaunch uav_abstraction_layer test_server.launch`

 * [test_light_simulation.launch](https://github.com/grvcTeam/grvc-ual/blob/master/uav_abstraction_layer/launch/test_light_simulation.launch): launches up to 3 UAVs in _light_ simulation with UAL server. UAVs can be controlled through the ROS services provided by UAL server (take_off, land, go_to_waypoint, set_position_error, set_velocity).

    `$ roslaunch uav_abstraction_layer test_light_simulation.launch`


## ROS executables ##

 * [test_ual_interfaces.cpp](https://github.com/grvcTeam/grvc-ual/blob/master/uav_abstraction_layer/src/test_ual_interfaces.cpp): uses UAL class interface to perform a simple mission.

    `$ rosrun uav_abstraction_layer test_ual_interfaces`