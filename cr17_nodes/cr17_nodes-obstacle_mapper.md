Takes in the obstacles and the current pose, and builds a map with the position of the obstacles, which it then publishes.

Input:
* obstacles found by the plane_detector (also called the obstacle detector). This input is the center of each obstacle, or perhaps, a couple of points in the center of the obstacle.
* The current pose


The current pose will be of the [geometry_msgs/Pose](http://docs.ros.org/api/geometry_msgs/html/msg/Pose.html) message type.

The obstacles will be of the [sensor_msgs/PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html) message type.

The map will be of the [nav_msgs/OccupancyGrid](http://docs.ros.org/api/nav_msgs/html/msg/OccupancyGrid.html) message type.