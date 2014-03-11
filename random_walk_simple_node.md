In this example a random walk algorithm is implemented. The goal is to demonstrate how to subscribe to the odometry and laser data and publish velocity commands to the robot. We would advise the use of the navigation stack over controlling the robot directly. There is also a small snippet of code showing how to control the pan and tilt module without using an action server (the same can be accomplished for the arm).

### How to run this node?
With the simulator running:

`$ rosrun hratc2014_entry_template random_walk_simple_node`

### Source code
Todo...

### Compiling the software
We need to tell ROS that we want to generate a new executable file on the CMakeLists.txt file:
```
add_executable(random_walk_simple_node examples/cpp/random_walk_simple.cpp)
```
We also need to link any necessary libraries agains our newly created node.
```
target_link_libraries(random_walk_simple_node ${catkin_LIBRARIES})
```

After that we just need to compile everything!
```
$ roscd
$ cd ..
$ catkin_make
```