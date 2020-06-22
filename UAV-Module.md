# UAV Module
The UAV module of system is based on two parts:
* Bebop2 urdf model
* Control Package

***

Both parts are integrated in this packages:
* rotors_simulator
* mav_comm
* bebop_autonomy
* BebopS
More detailed descriptions of each package can be found in repository.
Main package is BebopS, which includes the others to make UAV control possible.
# Bebop2 urdf model
This can be found in Software/BebopS/urdf, and is based on standard bebop2 urdf, but contains some colour modifications to differentiate forward vs backward movements.
# Control Package
Control suite is mainly programmed on cpp, and it contains lots of nodes, but there is two main scripts:
## position_controller_node.cpp
This node is the one that mainly control the UAV. Here, PID regulator is implemented to face control position and orientation. Here, trajectories or waypoints are not considered, it is just a position controller.
## waypoints_publisher.cpp
This is the node which interacts with server to make possible path following. Basically, when server indicates that new target point is ready, this node modifies target of position controller node (previously described) and starts a countdown to check if UAV reaches the target to accept or decline next waypoint.

