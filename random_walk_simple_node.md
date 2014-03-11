In this example a random walk algorithm is implemented. The goal is to demonstrate how to subscribe to the odometry and laser data and publish velocity commands to the robot. We would advise the use of the navigation stack over controlling the robot directly. There is also a small snippet of code showing how to control the pan and tilt module without using an action server (the same can be accomplished for the arm).

### How to run this node?
With the simulator running:

`$ rosrun hratc2014_entry_template random_walk_simple_node`

### Source code
We start by defining a `ros::Publisher` to send velocity commands to the robot and two `ros::Subscriber` for  getting data from the robot's odometry and the laser range finder:
```cpp
    ros::Publisher cmd_vel_pub_;
    ros::Subscriber laser_sub_;
    ros::Subscriber odom_sub_;

    ...

    cmd_vel_pub_ = n_.advertise<geometry_msgs::Twist>("/husky/cmd_vel", 10);
    laser_sub_ = n_.subscribe("scan", 10, &Robot::laserCallback, this);
    odom_sub_ = n_.subscribe("odom", 10, &Robot::odomCallback, this);
```

Sending velocity commands to the Husky is very easy (keep in mind that you should keep publishing commands even if they don't change, otherwise the Husky will stop, it's a safety thing!):
```cpp
void Robot::setSpeed(double linear_speed, double angular_speed)
{
    geometry_msgs::Twist msg;
    msg.linear.x = linear_speed;
    msg.angular.z = angular_speed;
    cmd_vel_pub_.publish(msg);
}
```

The same goes for reading data from the laser, it this case we are just looking for the smallest laser reading to determine if there is an obstacle present or not: 
```cpp
void Robot::laserCallback(const sensor_msgs::LaserScan::ConstPtr& msg)
{
    std::vector<float> ranges(msg->ranges.begin(), msg->ranges.end());
    std::vector<float>::iterator range_it = std::min_element(ranges.begin(), ranges.end());

    //ROS_INFO("Smallest range is %lf", *range_it);

    if(*range_it < min_range_) obstacle_ = true;
    else obstacle_ = false;
}
```

And getting the odometry of the robot is a walk in the park:
```cpp
void Robot::odomCallback(const nav_msgs::Odometry::ConstPtr& msg)
{
    x_ = msg->pose.pose.position.x;
    y_ = msg->pose.pose.position.y;
    yaw_ = tf::getYaw(msg->pose.pose.orientation);
}
```

Finnaly there is a small snippet of code at the start of the `main()` function that shows how to control the pan and tilt unit without an action server. Something similar can be accomplished for the arm:
```cpp
    // Lets just make sure the laser is on the upright position, otherwise we might see the arm as an obstacle!
    ros::Publisher ptu_d46_pub = n.advertise<trajectory_msgs::JointTrajectory>("/ptu_d46_controller/command", 10);

    trajectory_msgs::JointTrajectory msg;
    msg.header.stamp = ros::Time::now();
    msg.points.resize(1);
    msg.joint_names.push_back("ptu_d46_pan_joint");
    msg.points[0].positions.push_back(0.0);
    msg.points[0].velocities.push_back(0.8);
    msg.points[0].accelerations.push_back(0.8);
    msg.joint_names.push_back("ptu_d46_tilt_joint");
    msg.points[0].positions.push_back(0.5);
    msg.points[0].velocities.push_back(0.8);
    msg.points[0].accelerations.push_back(0.8);
    msg.points[0].time_from_start = ros::Duration(1.0);

    ros::Duration(1.0).sleep();

    ptu_d46_pub.publish(msg);
```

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