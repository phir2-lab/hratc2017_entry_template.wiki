In this example we show how to tell the HRATC 2015 Judge that we found a mine!

### How to run this node?
With the simulator running:

`$ rosrun hratc2015_entry_template set_mine_node _x:=2.19 _y:=1.76`

Note that we are using the ROS parameter server to inject coordinates into the node.

### Source code
We start by creating a `ros::Publisher` for setting mines:
```cpp
ros::Publisher pub = n.advertise<geometry_msgs::PoseStamped>("/HRATC_FW/set_mine", 1);
```

Note that we are using a [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

Next we compose our message:
```cpp
geometry_msgs::PoseStamped mine_pose;
mine_pose.header.stamp = ros::Time::now();
mine_pose.header.frame_id = frame_id;
// We're actually only using a point x y...
mine_pose.pose.position.x = x;
mine_pose.pose.position.y = y;
mine_pose.pose.position.z = 0.0;
mine_pose.pose.orientation = tf::createQuaternionMsgFromYaw(0.0);
```

Don't forget to send a frame_id with your message, identifying the frame referential on which you are setting your mine!

Finally we just publish the message:
```cpp
pub.publish(mine_pose);
```

### Compiling the software
We need to tell ROS that we want to generate a new executable file on the CMakeLists.txt file:
```
add_executable(set_mine_node examples/cpp/set_mine.cpp)
```
We also need to link any necessary libraries agains our newly created node.
```
target_link_libraries(set_mine_node ${catkin_LIBRARIES})
```

After that we just need to compile everything!
```
$ roscd
$ cd ..
$ catkin_make
```

So now you know how to tell the HRATC 2015 Judge that you found a mine. This is mandatory, otherwise the Judge will not know which minds your algorithm found!