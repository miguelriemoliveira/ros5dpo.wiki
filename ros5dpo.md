# About the Project


This project is designed to provide an interface between the RTDB and the INESC 5dpo MSL.

The database is Real-Time Database (RTDB) middleware for collaborative robotics. Check https://code.google.com/p/rtdb/ for more info.

The need for interfacing ROS with the RTDB is to be able to use the CAMBADA's simulation tool. Check http://robotica.ua.pt/CAMBADA/. 

# Prerequisites

We need the CAMBADA public code. However, some changes had to be made to the original code. To install run:

``git clone https://github.com/miguelriemoliveira/cambada-pub``

Follow the instructions on the README file to configure and compile.

Note: If you are using an old cambada-pub-original folder, compile with:

```
make all tools csim-exec
```

NOTE: although they say its for Ubuntu 14.04, I have tested with 12.04 LTS and it works fine.

You also need to install the following packages:

``sudo apt-get install wmctrl ruby``

And to give execution permissions to the scripts in the bin

``chmod ugo+x $CAMBADA_DIR$/bin/*``

```
sudo ldconfig
```

# Installation

Download the ros5dpo repository into one of your catkin workspaces (or create a new one)

``git clone https://github.com/miguelriemoliveira/ros5dpo``

Edit the CMakeLists.txt of the rtdb2ros package, and change line 

 set(CAMBADA_DIR "/home/mike/workingcopy/cambada-pub")

By replacing the directory to the path of your cambada-pub

To compile, from your catkin_ws directory, run

``catkin_make``

# How to run

First, we need to launch the CAMBADA simulator, from the cambada-pub/bin directory, run the following commands.
To launch the simulator and basestation

``sudo ./sim``

To launch a CAMBADA agent (e.g., we will use agent number 5)
 
``sudo ./simAgents 5``

To run a rtdb2ros node for agent 3, first run in a shell

$ roscore

In a second shell,  go to the devel/lib/rtdb2ros directory

``cd ~/catkin_ws/devel/lib/rtdb2ros``

Set the environment environment variable AGENT to 3

``export AGENT=3``

Run the node

``sudo -E ./rtdb2ros_node``

Alternative (run the node using a launch file):
First, login as a sudo

``sudo -s``

Then, call the launch file:

``roslaunch rtdb2ros rtdb2ros.launch agent_id:=3``

## Subscribed topics

The node subscribes to topic 

> /velocity_cmd_agent[AGENT]([http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html | geometry_msgs/Twist])

where AGENT is the environment variable we set before.

Tip: you can set the default agent to 1 by adding export AGENT=1 to your .bashrc
 
## Published topics

The node publishes

> /odom_agent[AGENT]([http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html | nav_msgs/Odometry])

In addition, also a tf transform is also broadcasted, from /odom_agent[AGENT] to /base_footprint_agent[AGENT]

# How to test

To test, after launching a rtdb node (for example for AGENT=3), we need to give a velocity command

``rostopic pub /3/velocity_cmd geometry_msgs/Twist "linear:
  x: 0.1
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 1.5" --rate 10``

The robot 3 in the simulator window starts moving around, which proves the rtdb2ros_node is correctly writing to the rtdb. 
To test the reading from the rtdb functionality, we can visualize the broadcasted transforms using rviz

``rosrun rviz rviz``

Add a new TF marker, and set Fixed Frame to /odom_agent3

You should see the robot moving around in rviz

# Launch the ros5dpo complete system

After launching the cambada simulator, run

``sudo -s``

then, run

``roslaunch ros5dpo_bringup bringup.launch agent_id:=1``

You can also specify the ip address where the decision is running:

``roslaunch rtdb2ros rtdb2ros.launch agent_id:=1 remote_ip_address:=127.0.0.1``

# Launch the complete system for robot 1

In the cambada-pub/bin directory, run

``export AGENT=1``

``sudo ./sim``

Close the cambada basestation

``sudo -s``

``roslaunch ros5dpo_bringup bringup.launch agent_id:=1``

You can also specify the ip address where the decision is running:

``roslaunch rtdb2ros rtdb2ros.launch agent_id:=1 remote_ip_address:=127.0.0.1``

Go to the 5dpo_msl_decision folder and run

``./decision data1``

_data1_ because this is the folder containing the configuration files of robot 1

# Run CAMBADA simulator and 5DPO system in different computers
To run the cambada simulator, go to the cambada-pub/bin directory, run

``sudo ./sim``

You can close the CAMBADA's basestation.
Next, launch the ros system, specifying the ip address of the computer which will be running the 5DPO decision software, e.g.:

``roscore``

``sudo -s``

``roslaunch ros5dpo_bringup bringup_all.launch remote_ip_address:=172.16.1.104``

To run the 5DPO decision system in other computer, go to the decision folder and run

``./decision data1``

On windows>Hardware>Configure>UDP make sure that the Flashbus ip address is set to 127.0.0.1 and Windows>Parameters>Config SimTwo IP and port are set to the ip address and port of the machine which is running the simulator, as well as the ip address in the main window bottom right corner