In this example we show how to read from the metal detector and index the readings to a different referential than that of the coils.

### How to run this node?
With the simulator running:

`$ rosrun hratc2015_entry_template read_metal_detector_node`

### Source code
In this example we are using a tf::MessageFilter to index the metal detector readings in space on a different referential than that of the message carrying the sensor data. In robotics frame referentials are somewhat of a headache. ROS takes care of that through [tf](http://wiki.ros.org/tf).

Before we jump into the source code, let's make sure we're all on the same page. The metal detector has 3 coils. Each coil is located somewhere on the antenna of the metal detector, and that antenna is moving, since both the robot and its arm are always on the move. In this case the frame referentials for each coil are "left_coil", "right_coil" and "middle_coil". The problem is that we want those readings to appear on a global referential, in this case, the referential "odom". And that's where the tf::MessageFilter steps in! Let's take a peak under the hood...

So we start by creating a subscriber, however this time we'll do it a little different from what you might be used to:
```cpp
    message_filters::Subscriber<metal_detector_msgs::Coil> md_sub_;
    tf::TransformListener tf_;
    tf::MessageFilter<metal_detector_msgs::Coil> * tf_filter_;
```

We initialise the subscriber along with the filter on the class constructor:
```cpp
    md_sub_.subscribe(n_, "coils", 10);
    tf_filter_ = new tf::MessageFilter<metal_detector_msgs::Coil>(md_sub_, tf_, target_frame_, 10);
    tf_filter_->registerCallback( boost::bind(&MetalDetector::msgCallback, this, _1) );
```

The callback function where all the magic happens looks something like this:
```cpp
    //  Callback to register with tf::MessageFilter to be called when transforms are available
    void msgCallback(const boost::shared_ptr<const metal_detector_msgs::Coil>& coil_ptr)
    {
        geometry_msgs::PointStamped point_in;
        point_in.header.frame_id = coil_ptr->header.frame_id;
        point_in.header.stamp = coil_ptr->header.stamp;
        point_in.point.x = 0.0;
        point_in.point.y = 0.0;
        point_in.point.z = 0.0;

        geometry_msgs::PointStamped point_out;
        try
        {
            tf_.transformPoint(target_frame_, point_in, point_out);

            // Note that z is the position of the coil, not the position of the possible metal sample!
             ROS_INFO("Coil %s with data ch0 %d ch1 %d ch2 %d at x %f y %f z %f",
                coil_ptr->header.frame_id.c_str(),
                coil_ptr->channel[0],
                coil_ptr->channel[1],
                coil_ptr->channel[2],
                point_out.point.x,
                point_out.point.y,
                point_out.point.z);
        }
        catch (tf::TransformException &ex)
        {
            ROS_WARN("Failure %s\n", ex.what());
        }
    }
```

Let's analyse that callback. We start by creating a point in space, with coordinates (0, 0, 0) on the frame referential of the coil message we just got, so that will be the centre of the coil:
```cpp
        geometry_msgs::PointStamped point_in;
        point_in.header.frame_id = coil_ptr->header.frame_id;
        point_in.header.stamp = coil_ptr->header.stamp;
        point_in.point.x = 0.0;
        point_in.point.y = 0.0;
        point_in.point.z = 0.0;
```

Next we change that point into the global referential, in this case "odom":
```cpp
            tf_.transformPoint(target_frame_, point_in, point_out);
```

And now we have the data from the coil, the time stamp, and where it was sampled in space! How cool is that?
```cpp
             // Note that z is the position of the coil, not the position of the possible metal sample!
             ROS_INFO("Coil %s with data ch0 %d ch1 %d ch2 %d at x %f y %f z %f",
                coil_ptr->header.frame_id.c_str(),
                coil_ptr->channel[0],
                coil_ptr->channel[1],
                coil_ptr->channel[2],
                point_out.point.x,
                point_out.point.y,
                point_out.point.z);
```

This sample code was based on [this](http://wiki.ros.org/tf/Tutorials/Using%20Stamped%20datatypes%20with%20tf%3A%3AMessageFilter) ROS tutorial.

### Compiling the software
We need to tell ROS that we want to generate a new executable file on the CMakeLists.txt file:
```
add_executable(read_metal_detector_node examples/cpp/read_metal_detector.cpp)
```
We also need to link any necessary libraries agains our newly created node.
```
target_link_libraries(read_metal_detector_node ${catkin_LIBRARIES})
```

After that we just need to compile everything!
```
$ roscd
$ cd ..
$ catkin_make
```

And that's it! You can use this technique to other sensors as well!
