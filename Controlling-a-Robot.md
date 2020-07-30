### Running a Script to Drive the Robot

In the last tutorial, we drove the simulated robot using keyboard commands. But this is not very interesting: we want robots that drive themselves! 

We've provided a simple script that creates a new node and publishes commands to the `/cmd_vel` topic. Run this script with
```
rosrun discoverlab_startup simple_driver.py
```

### Modifying the Script

Unfortunately, our simple script just drives the robot forward until it crashes into a wall. Your next challenge is to modify the script so that the robot drives in a circle. 

The script itself is located in the `src` folder, and is called `simple_driver.py`. Open it with your favorite text editor (I prefer [vim](https://www.vim.org/), more beginner-friendly options include [sublime](https://www.sublimetext.com/) and [visual studio code](https://code.visualstudio.com/)).

Modify lines 29 to 32 to make the robot drive in a circle. It may help to look back at what the `cmd_vel` topic looks like when the keyboard is used to control the robot. 

### Saving and Uploading the Changes

Now that you've modified the script to your liking, it's time to back it up using git. Git allows us to keep track of changes we've made, share code easily, and roll-back changes if we need to. 

First, stop any running simulation windows by pressing [ctrl]-C and navigate to the `discoverlab_startup` folder. 

You can see the status of all the files by running `git status`. There should be one modified file, `simple_driver.py`. 

Indicate that you would like to save this change by running `git add simple_driver.py`. Now, if you run `git status` again, it should show that `simple_driver.py` is staged for commit. 

Next, we will commit (a.k.a. save) the changes by running
```
git commit -m "[my commit message]"
```
Replace [my commit message] with a concise description of the changes you made. 

Now the changes have been saved locally. Every once and a while, it is a good idea to push these changes back to the remote repository for backup. Do this by running
```
git push origin master
```
You will probably need to enter your github username and password. Then you should see the changes reflected at `github.com/[your username]/discoverlab_startup`. 

### Next Steps

Congratulations, you've completed the basic workflow of working in our lab. Possible next steps include:

- Learn more about ROS using the [ROS tutorials](http://wiki.ros.org/ROS/Tutorials)
- Check out the [turtlebot tutorials](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/) for some details on the robots that we have in our lab
- Make further modifications of the example script so that the robot uses the laser scan and odometry data