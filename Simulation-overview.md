A combination of Gazebo and ROS has been chosen to achieve the objectives of the project. The simulation seeks to be a faithful representation of the designed system. Given this purpose, it includes both the UAV and the UGV which are controlled by the server, represented physically with a computer. All these elements are placed in a customized environment with the tennis court and some buildings similar to the scenario which would be found at the ETSII facilities.

***

## Simulation sequence

Once the start order is given by the user through the server's basic interface, the first simulation phase is initiated with the drone's flight. For that purpose, a series of calculated coordinates and orientations have been previously set and are given to the drone by the server. When the UAV reaches a partial target point, a new one is provided by the server. This sequence ends with the UAV returning home after having taken a representative image of the court.

That image is sent to the server, where it is processed and the balls which have to be picked up are recognized. Having their position, they are ordered to create the shortest possible route for the UGV. The procedure for implementing those movement orders for the UGV is similar to the one with the drone target points. The movement orders are then sent to the UGV, that then moves sequentially to each indicated point.