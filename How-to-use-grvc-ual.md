grvc-ual allows you to control multiple UAVs in real or simulated experiments without prior knowledge of the specific autopilot. There some examples that you can run for testing the repo, and you can use the code of these examples to build your own apps using grvc-ual.

## Launch files ##

 * [test_simulate.launch](https://github.com/grvcTeam/grvc-ual/blob/master/px4_bringup/launch/test_simulate.launch): launches up to 3 UAVs in _sitl_ simulation.

    `$ roslaunch px4_bringup test_simulate.launch`

 * [test_server.launch](https://github.com/grvcTeam/grvc-ual/blob/master/uav_abstraction_layer/launch/test_server.launch): launches up to 3 UAVs in _sitl_ simulation with UAL server.

    `$ roslaunch uav_abstraction_layer test_server.launch`

## ROS executables ##

 * [test_ual_interfaces.cpp](https://github.com/grvcTeam/grvc-ual/blob/master/uav_abstraction_layer/src/test_ual_interfaces.cpp): uses UAL class interface to perform a simple mission.

    `$ rosrun uav_abstraction_layer test_ual_interfaces`