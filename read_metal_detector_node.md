In this example we show how to read from the metal detector and index the readings to a different referential than that of the coils.

### How to run this node?
With the simulator running:

`$ rosrun hratc2014_entry_template read_metal_detector_node`

### Source code
Todo...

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