Mapping refers to the process of building a map of the environment. We will use the LIDAR for measurement and build a 2D map of the environment, which can be the track or a hallway. 

The main challenge lies in the fact that the information of the map can't be measured with a stationary robot due to occlusions and sensor range. Therefore, the robot has to move while making measurements. Since we can't predict the pose of the robot perfectly due to dynamics noise (tire slipping, inaccorate calibration, unmodeled effects, etc.), we need to use the measurements to correct the pose, and the pose prediction to correct the mreasurements.  This process is called SLAM (Simultaneous Localization and Mapping)

### Simulation

To do SLAM in simulation, first launch the simulator

```bash
ros2 launch
```

ros2 launch dcsl_f1tenth sim_slam_online_sync_launch.py