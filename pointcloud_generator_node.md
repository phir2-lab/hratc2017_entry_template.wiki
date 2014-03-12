In this example we show how to control the pan and tilt module using an action server. This example is used to generate a 3D point cloud by means of the [laser_assembler](http://wiki.ros.org/laser_assembler) package.

### How to run this node?
With the simulator running:

`$ roslaunch hratc2014_entry_node pointcloud_generator.launch`

A [launch](http://wiki.ros.org/roslaunch) file allows us to start more than one node at once. If you open the pointcloud_generator.launch file you'll notice that two nodes are being launched:
```
<launch>

	<!-- Laser Assembler - Converts laser scans to a PointCloud2 message using the pan and tilt unit -->
  	<node type="laser_scan_assembler" pkg="laser_assembler" name="laser_scan_assembler" output="screen">
    		<param name="max_scans" type="int" value="100" />
    		<param name="fixed_frame" type="string" value="base_link" />
  	</node>

	<!-- PointCloud Generator - Tilts the laser and generates PointCloids -->
  	<node type="pointcloud_generator_node" pkg="hratc2014_entry_template" name="pointcloud_generator" output="screen">
		<param name="lower_tilt" value="0.0" />
		<param name="upper_tilt" value="0.5" />
		<param name="tilt_speed" value="0.4" />
	</node>

</launch>
```

You can open rviz to see the point cloud being generated.
```
roscd hratc2014_entry_template
rosrun rviz rviz husky.rviz
```

You should see something like this:

![](http://www2.isr.uc.pt/~embedded/events/HRATC2014/Screenshots/rviz_pointcloud.png)

In this case the robot was facing some trees:

![](http://www2.isr.uc.pt/~embedded/events/HRATC2014/Screenshots/husky.png)

In this case we are launching not only the example code discusses here, but we are also starting the laser_scan_assembler node, which is what we are using to create a 3D point cloud! Also note how to use the launch file to send parameters to the nodes.

### Source code
We start by subscribing to the action server that controls the pan and tilt module, we will be using a [FollowJointTrajectory](http://docs.ros.org/api/control_msgs/html/action/FollowJointTrajectory.html) action:

```cpp
actionlib::SimpleActionClient<control_msgs::FollowJointTrajectoryAction> tilt_ac("/ptu_d46_controller/follow_joint_trajectory", true);
ROS_INFO("PointCloud Generator -- Waiting for tilt action server to start...");
tilt_ac.waitForServer();
ROS_INFO("PointCloud Generator -- Got it!");
```

The goals are sent using a control_msgs/FollowJointTrajectoryGoal message:

```cpp
control_msgs::FollowJointTrajectoryGoal goal;
goal.trajectory.header.stamp = ros::Time::now();
goal.trajectory.joint_names.resize(2);
goal.trajectory.points.resize(1);
goal.trajectory.joint_names[0] = "ptu_d46_pan_joint";
goal.trajectory.points[0].positions.push_back(0.0);
goal.trajectory.points[0].velocities.push_back(0.0);
goal.trajectory.joint_names[1] = "ptu_d46_tilt_joint";
goal.trajectory.points[0].positions.push_back(tilt);
goal.trajectory.points[0].velocities.push_back(tilt_speed);
goal.trajectory.points[0].time_from_start = ros::Duration(0.5);
goal.goal_tolerance.resize(2);
goal.goal_tolerance[0].name = "ptu_d46_pan_joint";
goal.goal_tolerance[0].position = 0.01;
goal.goal_tolerance[1].name = "ptu_d46_tilt_joint";
goal.goal_tolerance[1].position = 0.01;
goal.goal_time_tolerance = ros::Duration(0.5);
```

You then send the goal and wait for a reply from the action server:

```cpp
tilt_ac.sendGoal(goal);

// Wait for the action to return
bool finished_before_timeout = tilt_ac.waitForResult(ros::Duration(timeout));

if(!finished_before_timeout)
{
    ROS_FATAL("PointCloud Generator -- Unable to move the laser to the start position!");
    ROS_BREAK();
}
```

### Compiling the software
We need to tell ROS that we want to generate a new executable file on the CMakeLists.txt file:
```
add_executable(pointcloud_generator_node examples/cpp/pointcloud_generator.cpp)
```
We also need to link any necessary libraries agains our newly created node.
```
target_link_libraries(pointcloud_generator_node ${catkin_LIBRARIES})
```

After that we just need to compile everything!
```
$ roscd
$ cd ..
$ catkin_make
```

And that's it! You can now control the pan and tilt module! If you would like to run a threaded action client you can learn how do to that on [this](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient%28Threaded%29) tutorial.

Controlling the arm is similar. You can also control both actuators without the use of an action client, by simply publishing on a command topic. The random walk examples have further information on this topic.