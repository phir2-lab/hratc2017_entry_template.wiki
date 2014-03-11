In this example we show how to sweep the arm of the husky using the action server.

### How to run this node?
With the simulator running:

`$ rosrun hratc2014_entry_template sweep_node`

### Source code
We start by subscribing to the action server that controls the pan and tilt module, we will be using a [FollowJointTrajectory](http://docs.ros.org/api/control_msgs/html/action/FollowJointTrajectory.html) action:

```cpp
    actionlib::SimpleActionClient<control_msgs::FollowJointTrajectoryAction> ac("/arm_controller/follow_joint_trajectory", true);
    ROS_INFO("Sweep -- Waiting for the action server to start...");
    ac.waitForServer();
    ROS_INFO("Sweep -- Got it!");
```

Creating a goal to send is straightforward:
```cpp
        control_msgs::FollowJointTrajectoryGoal goal;
        goal.trajectory.header.stamp = ros::Time::now();
        goal.trajectory.joint_names.resize(4);
        goal.trajectory.points.resize(1);
        goal.trajectory.joint_names[0] = "upper_arm_joint";
        goal.trajectory.points[0].positions.push_back(height);
        goal.trajectory.points[0].velocities.push_back(speed);
        goal.trajectory.points[0].accelerations.push_back(acceleration);
        goal.trajectory.joint_names[1] = "lower_arm_joint";
        goal.trajectory.points[0].positions.push_back(height);
        goal.trajectory.points[0].velocities.push_back(speed);
        goal.trajectory.points[0].accelerations.push_back(acceleration);
        goal.trajectory.joint_names[2] = "metal_detector_arm_joint";
        goal.trajectory.points[0].positions.push_back(-1*height);
        goal.trajectory.points[0].velocities.push_back(speed);
        goal.trajectory.points[0].accelerations.push_back(acceleration);
        goal.trajectory.joint_names[3] = "arm_axel_joint";
        goal.trajectory.points[0].positions.push_back(position = position == min ? max : min);
        goal.trajectory.points[0].velocities.push_back(speed);
        goal.trajectory.points[0].accelerations.push_back(acceleration);
        goal.trajectory.points[0].time_from_start = ros::Duration(2.0);
        goal.goal_tolerance.resize(4);
        goal.goal_tolerance[0].name = "upper_arm_joint";
        goal.goal_tolerance[0].position = 0.01;
        goal.goal_tolerance[1].name = "lower_arm_joint";
        goal.goal_tolerance[1].position = 0.01;
        goal.goal_tolerance[2].name = "metal_detector_arm_joint";
        goal.goal_tolerance[2].position = 0.01;
        goal.goal_tolerance[3].name = "arm_axel_joint";
        goal.goal_tolerance[3].position = 0.01;
        goal.goal_time_tolerance = ros::Duration(0.5);
```

A couple of things to note. The arm of the Husky is a parallelogram, however ROS does not support parallel manipulators. To deal with this problem Gazebo believes that the arm has two extra active joints. On the real Husky you only need to set the "upper_arm_joint" and the "arm_axel_joint", nevertheless sending commands to all joints will also work, since they don't actually exist as active joints they are ignored. For this to work in Gazebo the "lower_arm_joint" should always be equal to the "upper_arm_joint" and the "metal_detector_arm_joint" should mimic the "upper_arm_joint" with a -1 multiplier.

Finally we send the goal to the arm:
```cpp
        ac.sendGoal(goal);

        // Wait for the action to return
        bool finished_before_timeout = ac.waitForResult(ros::Duration(30.0));

        if(!finished_before_timeout)
        {
            actionlib::SimpleClientGoalState state = ac.getState();
            ROS_ERROR("Sweep -- %s!", state.toString().c_str());
        }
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

Now you can control the arm of the Husky! Controlling the pan and tilt unit is similar. You can also control both actuators without the use of an action client, by simply publishing on a command topic. The random walk examples have further information on this topic.
