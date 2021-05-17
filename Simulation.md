## Getting started
This page describes the parameters and launch sequence for all the simulation startup options.

First, in all terminals you will use with LoCoBot:

>> source ~/pyenv_pyrobot_python2/bin/activate

or, use the shortcut:
>> load_pyrobot_env

## Launching the simulation

This command will start up all of the nodes you'll use on the robot side of the LoCoBot simulation at once:

>> roslaunch locobot_control locobot_hospital_all.launch 

### Parameters

We've included several parameters that you can set from the command line with this launch file.  Some of these are inherited from pyrobot and you won't want to change them unless you're making some major modifications to the code:

    <arg name="use_base" default="true"/>
    <arg name="use_arm" default="true"/>
    <arg name="use_camera" default="true"/>

You can choose whether you want to start RViz for visualization:

    <arg name="use_rviz" default="true"/>

If you're running the simulation, you'll want to leave this at the default; to connect with the real robot, you'll set it to false:

    <arg name="use_sim" default="true"/>

Finally, these parameters are the ones you'll likely want to change regularly:

    <arg name="use_laser" default="true"/>
    <arg name="world_name" default="hospital"/>
    <arg name="world_file" default="$(find tn_locobot_gazebo)/worlds/$(arg world_name).world"/>

The "use_laser" argument tells the launch sequence whether you want to simulate the LoCoBot with a laser rangefinder installed, or without.  Both the URDF and the control software start differently depending on the value of "use_laser".  The LiDAR simulation is resource-intensive, so if your system is having issues with performance, try setting this to "false".

The "world_name" and "world_file" arguments work together.  If you want to spawn your robot in one of the other provided world files in the tn_locobot_gazebo package, you can pass the name to "world_name".  For example, you can start up the easy-to-navigate Shapes world by typing:

>> roslaunch locobot_control locobot_hospital_all.launch world_name:="shapes"

The "world_file" argument allows you to pass an entire filepath to the launch file, in case you want to launch in a world from a different package.

## File structure for the simulation

### URDF 

The "tn_locobot_description" package contains the modified URDF with code to simulate the laser rangefinder.  If running with "use_laser" = "true" (the default), this URDF will be spawned.  Otherwise, the baseline URDF is spawned.  This is actually triggered within the "gazebo_locobot.launch" file.

### Launch files

In order to make modifications at the appropriate place for the laser rangefinder, we've had to create our own structure mirroring that of the baseline pyrobot implementation.  The launch structure is something like this:

* locobot_hospital_all.launch
    * set environment variables
    * start video server and flask bridge nodes
    * start control node with laser on/off argument
    * tn_locobot_ctrl/launch/main.launch
        * starts generic control nodes (turtlebot base, and such)
        * starts move_base and moveit
        * locobot_gazebo/launch/gazebo_locobot_control.launch
            * starts controllers
        * tn_locobot_control/launch/gazebo_locobot.launch
            * spawns robot
            * tn_locobot_control/launch/basic_world.launch
                * starts Gazebo and launches the appropriate world file 

## What's next?

Now that you have the simulation running locally, you can interact with it from the command line (don't forget to source your new terminal!) or start up the web server interface via the methods described in the [local](https://github.com/sherrardTr4129/LoCoBot-Telenursing-Platform/wiki/Local-Web-Interface) or [remote](https://github.com/sherrardTr4129/LoCoBot-Telenursing-Platform/wiki/Remote-Web-Server) tutorials.
