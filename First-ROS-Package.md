In this tutorial, you will learn how to create a new ROS package. Further details can be found at the [ROS Beginner Tutorials](http://wiki.ros.org/ROS/Tutorials). We assume you are running Ubuntu 16.04, have installed ROS Kinetic, and know the basics of working in the terminal. 

### Create a ROS/catkin workspace

First you will need to create a ROS workspace. Usually this is a folder called `catkin_ws`, located in your home directory. Follow the instructions on [this page](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) to do so. 

### Clone this package using git

The ROS Beginner Tutorials show you how to create your own package from scratch. Feel free to look into that if you're interested, but here we'll show you how to copy and modify an existing package, which I find to be a more common workflow. 

You will need a github account. Make one if you don't have one already. (If you use your nd.edu email, then you automatically get a ``pro'' account, which includes nice things like private repositories). 

Next, fork this repository (discoverlab_startup). Now you should have your own copy of this repo at `github.com/[your username]/discoverlab_startup`. Now you can make your own custom changes and back them up remotely, without overwriting anything on the original repo. 

Once you have a fork, clone this fork to `~/catkin_ws/src`. This can be done with the following steps:
- Open a new terminal window
- Change directory by running `cd ~/catkin_ws/src`
- Clone the repository by running `git clone github.com/[your username]/discoverlab_startup`. 
Now you should see a folder called `discoverlab_startup` inside the `catkin_ws/src` folder. Congratulations, you have successfully cloned the package!

### Final Setup

In order for ROS to recognize that a new package has just been dropped in, you need to run the following lines:
```
source ~/catkin_ws/devel/setup.bash
source /opt/ros/kinetic/setup.bash
```
These lines will need to be run every time you open a terminal, so I suggest you add them to the file in your home directory called `.bashrc`. This (hidden) file gets run every time you open a terminal window. 

Finally, navigate to the `catkin_ws` directory (`cd ~/catkin_ws`) and run the command
```
catkin_make
```
This compiles everything in the ROS workspace. 

You should now be able to run `roscd discoverlab_startup` from any directory and end up in `~/catkin_ws/src/discoverlab_startup`. This confirms that the package has been installed correctly. 

&nbsp;

Next Tutorial: [running a simulation](Run-a-Simulation).