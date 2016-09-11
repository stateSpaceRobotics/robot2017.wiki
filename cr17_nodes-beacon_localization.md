Takes in the LIDAR scan and determines the location of the robot based off the beacon.

The scan input is of type [sensor_msgs/LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html).

The lidar_pose output is of type [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).