In this example a random walk algorithm is implemented with the purpose of exemplifying the ROS [navigation](http://wiki.ros.org/navigation) stack. A random goal is set, the navigation stack manages path planning and obstacle avoidance. There is also a small snippet of code showing how to control the pan and tilt module without using an action server (the same can be accomplished for the arm).

### How to run this node?
With the simulator running we'll be launching ROS navigation stack (which is configured for the Husky on the hratc2015_entry_template package) prior to running the example node:
```
$ roslaunch hratc2015_entry_template navigation.launch
$ rosrun hratc2015_entry_template random_walk_navigation_node
```

Furthermore if you open rviz you should be able to see the obstacles that the navigation stack is getting from the laser:
```
$ roscd hratc2015_entry_template
$ rosrun rviz rviz husky.rviz
```

![](http://www2.isr.uc.pt/~embedded/events/HRATC2014/Screenshots/rviz_navigation.png)

### Source code
We start by creating a `RandomWalk()` class where all the fun will be happening! We have a few callbacks for dealing with the navigation action server plus the action client object itself.
```cpp
typedef actionlib::SimpleActionClient<move_base_msgs::MoveBaseAction> MoveBaseClient;

class RandomWalk
{
public:
    RandomWalk();
    void sendNewGoal();
    void setLimits(double min_x, double max_x, double min_y, double max_y);

private:
    void goalDoneCallback(const actionlib::SimpleClientGoalState &state, const move_base_msgs::MoveBaseResultConstPtr &result);
    void goalActiveCallback();
    void goalFeedbackCallback(const move_base_msgs::MoveBaseFeedbackConstPtr &feedback);

    MoveBaseClient ac_;

    double min_x_;
    double max_x_;
    double min_y_;
    double max_y_;
};
```

On the constructor we wait for the action server to come online, with a timeout of 5 seconds.
```cpp
RandomWalk::RandomWalk() : ac_("move_base", true)
{
    ROS_INFO("Waiting for the move_base action server to come online...");
    if(!ac_.waitForServer(ros::Duration(5.0)))
    {
        ROS_FATAL("Did you forget to launch the ROS navigation?");
        ROS_BREAK();
    }
    ROS_INFO("Found it!");
}
```

Sending a goal to the navigation stack is easy, we just need to provide a frame_id, a time stamp and a pose for the robot (x, y, yaw), which in this case we are randomly generating inside the desired area (since it's a random walk!).
```cpp
void RandomWalk::sendNewGoal()
{
    move_base_msgs::MoveBaseGoal goal;

    goal.target_pose.header.frame_id = "/odom";
    goal.target_pose.header.stamp = ros::Time::now();

    srand(time(NULL)); //pseudo random number generator has been passed current time as seed value

    double x = (double(rand()) / double(RAND_MAX)) * (max_x_-min_x_) + min_x_;
    double y = (double(rand()) / double(RAND_MAX)) * (max_y_-min_y_) + min_y_;
    double yaw = (double(rand()) / double(RAND_MAX)) * 2*M_PI - M_PI;

    goal.target_pose.pose.position.x = x;
    goal.target_pose.pose.position.y = y;
    goal.target_pose.pose.orientation = tf::createQuaternionMsgFromYaw(yaw);

    ROS_INFO("Sending a new goal to move_base x %lf y %lf yaw %lf", x, y, yaw);

    ac_.sendGoal(goal, boost::bind(&RandomWalk::goalDoneCallback, this, _1, _2), boost::bind(&RandomWalk::goalActiveCallback, this), boost::bind(&RandomWalk::goalFeedbackCallback, this, _1));
}
```

Notice that we finish by calling the `sendGoal()` function which takes as arguments 3 callback funtions. These are, the `goalDoneCallback()`, the `goalActiveCallback()` and the `goalFeedbackCallback()`.

The `goalDoneCallback()` function allows you to know when the navigation stack is done, even if it failed.
```cpp
void RandomWalk::goalDoneCallback(const actionlib::SimpleClientGoalState &state, const move_base_msgs::MoveBaseResultConstPtr &result)
{

    if(state.state_ == actionlib::SimpleClientGoalState::SUCCEEDED)
        ROS_INFO("The goal was reached!");

    if(state.state_ == actionlib::SimpleClientGoalState::ABORTED)
        ROS_WARN("Failed to reach the goal...");

    sendNewGoal();
}
```

The `goalActiveCallback()` function lets you know when your goal is active, and the `goalFeedbackCallback()` function, well, gives you feedback! In this case feedback means, where the robot is!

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
add_executable(random_walk_navigation_node examples/cpp/random_walk_navigation.cpp)
```
We also need to link any necessary libraries agains our newly created node.
```
target_link_libraries(random_walk_navigation_node ${catkin_LIBRARIES})
```

After that we just need to compile everything!
```
$ roscd
$ cd ..
$ catkin_make
```

And that's it! You can now use the navigation stack to move your robot around!