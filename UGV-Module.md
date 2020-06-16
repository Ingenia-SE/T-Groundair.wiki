# UGV Module

The UGV portion of the design is composed of two differentiated parts:
* Pioneer-3AT model
* Control package


***

## Pioneer-3AT Model

The Pioneer-3AT model is taken from the official Mobile Robots repository. URDF files, definitios and more information on how to introduce the model into Gazebo can be found on the repository: https://github.com/MobileRobots/amr-ros-config

## Control Package

The control suite is programmed on python and is composed of two different ros nodes contained in two python scripts:
* ugv_server.py
* position_control.py

### ugv_server.py

This node is responsible for interfacing between the UGV and the overall server. It relays messages between both systems and decouples the operation of the UGV from that of the wider system.

It receives messages containing waypoint information from the server and sends them to the UGV. At the same time it receives information about the current status of the UGV and sends them back to the server.

### position_control.py

This node receives waypoint information from the ugv_server. A state machine controls the operation of the UGV, which follows the following basic pattern:
1. Receive waypoint information
2. Move to waypoint
3. Wait for next waypoint

At any point, the server can send an emergency message to the UGV forcing it to stop. The internal PID controller calculates the desired linear and angular velocities to reach the desired waypoint, which are then transformed into the necessary angular velocities of each of the UGV's wheels.