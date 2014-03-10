In this example we show how to control the pan and tilt module using an action server. This example is used to generate a 3D point cloud by means of the [laser_assembler](http://wiki.ros.org/laser_assembler) package.

### How to run this node?
With the simulator running:

`$ roslaunch hratc2014_entry_node pointcloud_generator.launch`

### Source code
We start by subscribing to the action server that controls the pan and tilt module:

`actionlib::SimpleActionClient<control_msgs::FollowJointTrajectoryAction> tilt_ac("/ptu_d46_controller/follow_joint_trajectory", true);<br>
    ROS_INFO("PointCloud Generator -- Waiting for tilt action server to start...");<br>
    tilt_ac.waitForServer();<br>
    ROS_INFO("PointCloud Generator -- Got it!");`