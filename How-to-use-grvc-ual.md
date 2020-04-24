**grvc-ual** allows you to control multiple UAVs in real or simulated experiments without prior knowledge of the specific autopilot. There are some examples on each backend that you can run for testing the repo, and you can use the code of these examples to build your own apps using **grvc-ual**.

There are different ways of using and interfacing with UAL, explained [here](https://github.com/grvcTeam/grvc-ual/wiki/UAL-interfaces).

In general, each backend should have a "server" node, which runs the corresponding backend with the UAL interface. Also, each backend should have at least a "server.launch" file and maybe a "simulation.launch" file. The instructions and details of each launch are on the corresponding backend wiki page:

* [Backend MAVROS](https://github.com/grvcTeam/grvc-ual/wiki/Backend-MAVROS)
* [Backend MAVLink](https://github.com/grvcTeam/grvc-ual/wiki/Backend-MAVLink)
* [Backend Gazebo Light](https://github.com/grvcTeam/grvc-ual/wiki/Backend-Gazebo-Light)
* [Backend DJI ROS](https://github.com/grvcTeam/grvc-ual/wiki/Backend-DJI-ROS)
* [Backend Unreal Engine](https://github.com/grvcTeam/grvc-ual/wiki/Backend-UE)

As a general rule, you can always run:

```
$ roslaunch ual_backend_{backend_name} server.launch
```