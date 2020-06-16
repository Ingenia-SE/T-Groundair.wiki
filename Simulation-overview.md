A combination of Gazebo and ROS has been chosen to reach the objectives of the Project. The built simulation seeks a faithful representation for the designed system. Given that purpose, it includes the UAV and the UGV which are controlled by the server, represented physically with a computer. All these elements are placed in a customized environment with the tennis court and some buildings similar to the scenario which would be found at ETSII facilities.

***

## Simulation sequence

Once the start order is given by the user through server's basic interface, the first simulation phase is the drone's flight. For that purpose, a joint of calculated coordinates and orientations has been previously set and is given to the drone by the server. When the UAV reaches the partial target point, a new one is provided by the server. This sequence ends with the UAV returning home

As a result, we got a working sequence which begins with a Server order. Later on, UAV begins receiving coordinates from a previously designed route in order to get to a point where a representative image of the tennis court can be taken. The balls are recognized and ordered attending to proximity to UGV criteria. Finally, UAV returns home and UGV begins its picking up labor.