Now that you have installed Ubuntu and ROS, and have also installed this package, let's take a look at some basic tasks.

### Start the simulator
This package includes a basic simulation of a robot. Launch this simulation with the commend
```
roslaunch discoverlab_startup start_stage_simulator.launch
```
You should see a window open with a simple robot, equipped with a laser range finder, that looks something like this:
![stage screenshot](https://raw.githubusercontent.com/DISCOVERLab/discoverlab_startup/master/stage_screenshot.png)

### Nodes and Topics

ROS is essentially a network of _nodes_, which pass messages to each other by writing information to different _topics_. You can see a list of nodes by opening a new terminal and running
```
rosnode list
```
At this point, there should be only two nodes: `/rosout`, which you don't need to worry about, and `/state_world`, which is the simulator. 

Similarly, you can list the current topics with
```
rostopic list
```
There are lots more topics. Of particular interest are `/cmd_vel`, which is how we send control inputs ("command velocities") to the robot, `/odom`, which stores odometry data, and `/base_scan`, which has data from the (simulated) laser scanner. 

We can look at the details of each topic using the `rostopic info` command. For example, `rostopic info /odom` tells us that this topic contains messages of type `nav_msgs/Odometry`, that the `state_world` node is publishing to the topic, and that there are currently no subscribers. 

We can look at what is being published using the `rostopic echo` command. Try looking at the `/odom` topic by running
```
rostopic echo /odom
```

### Moving the robot
To move the robot, we need a node that publishes to the `/cmd_vel` topic. Fortunately, there are some builtin packages that do just that based on keyboard input. Open a new terminal and run
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

Move the robot around a bit! In a different terminal window, take a look at the different nodes and topics. Notice that there is a new node which is publishing to the `/cmd_vel` topic. Take a look at what sort of messages are being sent on `cmd_vel`. 

&nbsp;

Next Tutorial: [controlling a robot](Controlling-a-Robot).