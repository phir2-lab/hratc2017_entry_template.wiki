This example is designed to guide you through the system capabilities. Thus it was made as plain as possible. This is not meant to be a complete and exhaustive tutorial. We are going to illustrate some of the basic features of the system using a sample code in python. There are snippets of code for most of the system capabilities in this package.

### How to run this node?
With the simulator running:

`$ rosrun hratc2014_entry_template control.py`

### Source code
This sample code uses a function called `KeyCheck(stdscr)` to handle key press events. ‘Esc’ escapes the system, the arrow keys move forward, backward and also turn the robot. By pressing the spacebar, the robot stops. When you press ‘x’ you set a mine position. There are many other possibilities for this code, explore it.

We import [rospy](http://wiki.ros.org/rospy), a library for accessing ROS using python. We also use [curses](http://docs.python.org/2/library/curses.html), a library for manipulating the terminal output. This is done in the function `showStats()`. Nonetheless, you can use any library of choice as long as it can be installed in the system.  

In the main function, we start rospy and subscribe to listen to our desired topics
```python
rospy.Subscriber("/coils", Coil, receiveCoilSignal)
```
After that, we start our control thread and spin the rospy loop in different threads.
```python
#Starting curses and ROS
Thread(target = StartControl).start()
Thread(target = spin).start()
```

We also import the ROS message types we want from the framework and initialize the variables used to extract data from the robot. For instance, the following code initializes the types of messages for metal detector coil information and the frames for both cameras of the robot (left and right).
```python
#Metal detector data
leftCoil = Coil()
middleCoil = Coil()
rightCoil = Coil()
# Camera data 
leftCamFrame = CompressedImage()
rightCamFrame = CompressedImage()
```

**Note:** We use CompressedImage since it may reduce wireless bandwidth usage.

Then, all you need to do is writing a callback function to extract data from the system. For the cameras, you get the current frame from the following callback function:
```python
def receiveRightFrame(rightFrameNow):
    np_arr = np.fromstring(rightFrameNow.data, np.uint8)
    rightFrameNow = cv2.imdecode(np_arr, cv2.CV_LOAD_IMAGE_COLOR)
    cv2.imshow("Right window", rightFrameNow)
    cv2.waitKey(3)
```

The callback retrieves and converts the current frame for the right camera. Similar mirrored functions exist for the left camera.

Metal detector coils information comes from the coil function:
```python
# Mine Detection Callback
def receiveCoilSignal(actualCoil):
    if actualCoil.header.frame_id == "left_coil":
        global leftCoil
        leftCoil = actualCoil
    elif actualCoil.header.frame_id == "middle_coil":
        global middleCoil
        middleCoil = actualCoil
    elif actualCoil.header.frame_id == "right_coil":
        global rightCoil
        rightCoil = actualCoil
```

Inside each coil message you will see different information. First, you realize that it can be the left, right or middle coil.

Every coil has three channels and three zeros - one zero per channel.. The raw measurement is provided by each channel, while the zero is a value configured _a priori_ for each channel, according to the soil type. The reading frequency for each coil is not constant and depend on the current reading.  However,  this is not simulated at this time.

In our example we show how to access different topics and messages. However, we are confident that through the topics of the previous session you will be capable of understand incoming messages from the system. Now, it is time to feed the system with commands and information! 

The robot motion is set by publishing in the following topic:
```python
pubVel = rospy.Publisher('/husky/cmd_vel', Twist) #constant speed
```

This is done as follows:
```python
pubVel.publish(t)
```

Moving the arm is straightforward. Pressing ‘y’ you toggle auto-sweeping on/off. But you can sweep manually using the keys ‘u’ and ‘i’. You can also press ‘o’ and ‘p’ to lift or ‘lower’ the metal detector antenna.

Competitors are also required to inform the positions where they believe there is a mine. This can be done by becoming a publisher to the following topic:
```python
pubMine = rospy.Publisher('/HRATC_Framework/set_mine', PoseStamped)
```

Then, you need to state where you have found a land mine - publishing in this topic for the referee to judge it. In our example this is done as follows:
```python
pubMine.publish(pose)
```

**TIP:** You need to set true mine positions - avoid false positives and false negatives. Avoid stepping over mines, mainly if it is one whose position is already known!

The information above covers the basic steps to retrieve data from the HRATC 2014 framework and also to control the movements of the robot.