The cr17 package has some dependencies on other packages.  This document is for storing how to set them up.

The teleoperation design (as of 9/11/16) requires the rospy_message_converter package by baalexander.  Run the following command in the catkin workspace you are using for this:

`git clone https://github.com/baalexander/rospy_message_converter.git`



For using a joystick, and required to build since some of the cpp files require it, the ROS package joy needs to be installed.  This can be installed by running the following command from anywhere in the terminal:

`sudo apt-get install ros-indigo-joy`