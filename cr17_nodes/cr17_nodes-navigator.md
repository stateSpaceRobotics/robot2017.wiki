Takes in a path to follow from the HLSM, the current pose, and the map.  It uses a particle field to determine the twist commands.

The input path will be of the type [nav_msgs/Path](http://docs.ros.org/api/nav_msgs/html/msg/Path.html).

The output commands will be [geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html).