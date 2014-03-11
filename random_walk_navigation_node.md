In this example a random walk algorithm is implemented with the purpose of exemplifying the ROS [navigation](http://wiki.ros.org/navigation) stack. A random goal is set, the navigation stack manages path planning and obstacle avoidance. There is also a small snippet of code showing how to control the pan and tilt module without using an action server (the same can be accomplished for the arm).

### How to run this node?
With the simulator running we'll be launching ROS navigation stack (which is configured for the Husky on the hratc2014_entry_template package) prior to running the example node:
```
$ roslaunch hratc2014_entry_template navigation.launch
$ rosrun hratc2014_entry_template random_walk_navigation_node
```

### Source code
We start by creating a `RandomWalk()` class where all the fun will be happening!
```cpp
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