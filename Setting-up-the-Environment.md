### Install Ubuntu 16.04

The robotics software we use requires the Ubuntu operating system. We use version 16.04 in the lab, even though it isn't the latest version anymore, since this is what is on some of the hardware. Using the same version of Ubuntu across the different systems makes things a lot easier. 

There are three options:

1. Use the computers in the lab. This is the least ideal option, since you'll need to come in to the lab to work on things, and won't have total control of the system. 
2. Use a [virtual machine](https://medium.com/@tushar0618/install-ubuntu-16-04-lts-on-virtual-box-desktop-version-30dc6f1958d0). This will be a lot slower than a natively installed version, but should work.
3. Install Ubuntu on your personal machine. I recommend dual booting. You should be sure to back up your computer before trying this. There are plenty of tutorials online, here is [one](https://www.linuxtechi.com/how-to-dual-boot-windows-10-ubuntu-16-04/). 
    - One important note here: the tutorial above has you make a separate `/home` partition, which stores user-specific files. I'd recommend not making such a separate home partition, and just using a single root (`/`) partition for everything. 

### Install ROS Kinetic

Once you have access to an Ubuntu machine, you should install ROS. You can follow the instructions [here](http://wiki.ros.org/kinetic/Installation/Ubuntu). The basic idea is to run

```
sudo apt install ros-kinetic-desktop-full
```

in a terminal. 

### Using the Terminal

The terminal is the primary way we interface with the computer and ROS. If you are not familiar with using the terminal, [this ebook](http://linuxcommand.org/tlcl.php) is a good place to start. 

&nbsp;


Next Tutorial: installing your [first ROS package](First-ROS-Package).