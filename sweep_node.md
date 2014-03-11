In this example we show how to sweep the arm of the husky using the action server.

### How to run this node?
With the simulator running:

`$ rosrun hratc2014_entry_template sweep_node`

### Source code
We start by creating the action client:
```cpp
    actionlib::SimpleActionClient<control_msgs::FollowJointTrajectoryAction> ac("/arm_controller/follow_joint_trajectory", true);
    ROS_INFO("Sweep -- Waiting for the action server to start...");
    ac.waitForServer();
    ROS_INFO("Sweep -- Got it!");
```

### Compiling the software
We need to tell ROS that we want to generate a new executable file on the CMakeLists.txt file:
```
add_executable(sweep_node examples/cpp/sweep.cpp)
```
We also need to link any necessary libraries agains our newly created node.
```
target_link_libraries(sweep_node ${catkin_LIBRARIES})
```

After that we just need to compile everything!
```
$ roscd
$ cd ..
$ catkin_make
```