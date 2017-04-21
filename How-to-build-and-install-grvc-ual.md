


There are no binary distributions for **grvc-ual**, so you need to download the source and build it yourself.
In order to use **grvc-ual**, you need a working installation of **ROS Kinetic**. Refer to [this site](http://wiki.ros.org/kinetic/Installation/Ubuntu) for installing it. All development is tested in Ubuntu 16.04.

# Building in Linux

### Installing dependencies

Before you can actually install the project, you need to install the following dependencies.
* Mavros for the back end communication with Pixhawk:

``$ sudo apt-get install ros-kinetic-mavros ros-kinetic-mavros-extras``

* If you want to use the joystick:

``$ sudo apt-get install ros-kinetic-joy``

### Creating your workspace
The first thing you need for this is a catkin workspace. If you already have a workspace you wish to use to build the packages, skip to "Downloading the source". If not, follow the instructions in [Create a ROS Workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).

We will assume you are creating your workspace in the **~/catkin_ws** folder.

### Downloading the source

The grvc-ual repository contains a folder with a set of packages. These packages need to reside in the src folder of your catkin workspace. To clone the repository into the right place:

    $ cd ~/catkin_ws/src
    $ git clone https://github.com/grvcTeam/grvc-ual.git

As a result, you should have a the repository in the path "~/catkin_ws/src/grvcQuadrotor"

### Support simulation and SITL

If you intend to use Software in the loop with PX4 (for example, to simulate in gazebo), you also need a custom flavour of PX4. To clone it with all its submodules:

    $ git clone --recursive https://github.com/grvcTeam/Firmware.git

Add a this line to your .bashrc to setup Gazebo for SITL (remember we are assuming your workspace is catkin_ws, change it accordingly if yours is different):
    
    source ~/catkin_ws/src/grvcQuadrotor/platform/px4_bringup/scripts/setup_gazebo.bash ~/catkin_ws/src ~/catkin_ws/src/Firmware/build_posix_sitl_default

Reload your bashrc

    $ source ~/.bashrc

Go to http://dev.px4.io/starting-installing-linux.html#installation and follow the section Installation instructions

Build your directory, and the PX4 firmware for sitl

    $ catkin_make
    $ cd src/Firmware
    $ make
    $ make posix_sitl_default gazebo