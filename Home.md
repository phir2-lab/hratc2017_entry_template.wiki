Welcome to the hratc2014_entry_template wiki! This package will help the HRATC 2014 competitors jump start their entry! To know more about HRATC 2014 visit http://www.isr.uc.pt/HRATC2014/

### Installation
To learn how to install the complete HRATC 2014 framework visit http://www.isr.uc.pt/HRATC2014/Simulator.html

### What will I find on this wiki?
On this wiki you'll find information regarding the examples present on the hratc2014_entry_template package, under the examples folder. These are divided into two sub-folders, cpp and py. Click on any of the nodes two find out more.

The cpp examples are:
* [pointcloud_generator_node](pointcloud_generator_node) - In this example we show how to control the pan and tilt module using an action server. This example is used to generate a 3D point cloud by means of the [laser_assembler](http://wiki.ros.org/laser_assembler) package.
* [random_walk_navigation_node](random_walk_navigation_node) - In this example a random walk algorithm is implemented with the purpose of exemplifying the ROS [navigation](http://wiki.ros.org/navigation) stack. A random goal is set, the navigation stack manages path planning and obstacle avoidance. There is also a small snippet of code showing how to control the pan and tilt module without using an action server (the same can be accomplished for the arm).
* [random_walk_simple_node](random_walk_simple_node) - In this example a random walk algorithm is implemented. The goal is to demonstrate how to subscribe to the odometry and laser data and publish velocity commands to the robot. We would advise the use of the navigation stack over controlling the robot directly. There is also a small snippet of code showing how to control the pan and tilt module without using an action server (the same can be accomplished for the arm).
* [read_metal_detector_node](read_metal_detector_node) - In this example we show how to read from the metal detector and index the readings to a different referential than that of the coils.
* [set_mine_node](set_mine_node) - In this example we show how to tell the HRATC 2014 Judge that we found a mine!
* [sweep_node](sweep_node) - In this example we show how to sweep the arm of the husky using the action server.

The py examples are:
* [control](control) - This example is designed to guide you through the system capabilities. Thus it was made as plain as possible. This is not meant to be a complete and exhaustive tutorial. We are going to illustrate some of the basic features of the system using a sample code in python. There are snippets of code for most of the system capabilities in this package.
* control_nocamera - Same as above but without the cameras.