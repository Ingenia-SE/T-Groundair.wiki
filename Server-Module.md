Server module software files are contained inside _ros_gazebo_v1_ package. When using the integrated version with the rest of the modules (UAV, UGV and Environment), the key code files, programmed in C++, are the following:

- **interface.cpp**, associated with the interface ROS node. It sends the start order to the simulation using the ROS topic _/interface_ and receives information of cycle ending using ROS topic _/central_ok_.

- **central_station.cc**, associated with the server ROS node. This node relates with UAV and UGV using a bidirectional topic structure with each one of the robots. The communication protocol is similar for both of them, receiving from server a new partial target point to move to when a confirmation from them of having reached the previous target is processed by server.

While target points for UAV are always the same, the ones for UGV are calculated taking the data from the drone image. Balls positions are set as explained below, and later they are ordered attending their proximity to UGV.


## Image recognition

The position of the balls which must be picked up by the UGV is identified with image recognition techniques. For that purpose, the computer vision library OpenCV is used. After receiving the image from the UAV, a color filter is applied in the first place. However, that’s not enough to identify the balls, as a similar color can be found in objects other than the balls. Thus, further size and form filters are also applied to remove all the noise in the image. Finally, the remaining pixels, corresponding to the balls in the photo taken by the drone, are grouped together and the position of each ball is registered.