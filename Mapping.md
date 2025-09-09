Mapping refers to the process of building a map of the environment. We will use the LIDAR for measurement and build a 2D map of the environment, which can be the track or a hallway. 

The main challenge lies in the fact that the information of the map can't be measured with a stationary robot due to occlusions and sensor range. Therefore, the robot has to move while making measurements. Since we can't predict the pose of the robot perfectly due to dynamics noise (tire slipping, inaccorate calibration, unmodeled effects, etc.), we need to use the measurements to correct the pose, and the pose prediction to correct the mreasurements.  This process is called SLAM (Simultaneous Localization and Mapping)

### Simulation

To do SLAM in simulation, first launch the simulator

```bash
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

Then launch the SLAM node

```bash
ros2 launch dcsl_f1tenth sim_slam_online_sync_launch.py
```

Launch the teleop node so you can move the car around with your joystick. 

```bash
ros2 launch dcsl_f1tenth [xbox_teleop_launch.py/logitech_teleop_launch.py]
```

Move the car around, you should see a map being created as you drive around. Drive around the track (select a track that's NOT Levine), and create the map. 

To save the map, you need to call the `savemap` ros service. The map in `.pgm` format will be saved in the working directory where the slam node is called. If you're not familiar with how to call a ros service? please refresh on the ROS tutorials. 




