Mapping refers to the process of building a map of the environment. We will use the LIDAR for measurement and build a 2D map of the environment, which can be the track or a hallway. 

The main challenge lies in the fact that the information of the map can't be measured with a stationary robot due to occlusions and sensor range. Therefore, the robot has to move while making measurements. Since we can't predict the pose of the robot perfectly due to dynamics noise (tire slipping, inaccorate calibration, unmodeled effects, etc.), we need to use the measurements to correct the pose, and the pose prediction to correct the mreasurements.  This process is called SLAM (Simultaneous Localization and Mapping)

## Simulation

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

### Turning up the noise

What we just did was without any dynamics noise, in that the `noisy_odom` perfectly aligns with `map`. Now, let's add some noise to make things more interesting. 

Go to `config/sim.yaml` in package `f1tenth_gym_ros`, and change the following parameters

```yaml
    # Noisy odom topics
    ego_noisy_odom_topic: 'noisy_odom'
    ego_odom_noise_cov_speed: 1.0 # change this to a positive value
    ego_odom_noise_cov_heading: 1.0 # change this to a positive value
```

Don't forget to build and source the package after your changes. This will add noise to the speed and heading of the simulated car. 

Launch the slam pipeline again, do you notice any difference? Why is there a difference? Is there a threshold where the noises are simply too large to work with?

## Physical Car

For the physical car, the relevant launch file is `exp_slam_online_sync_launch.py`

You may find that mapping is a lot more difficult than in simulation. This is largely due to bias in the dynamics model, or in ros terms, the odometry. Follow [this tutorial](https://f1tenth.readthedocs.io/en/stable/getting_started/driving/drive_calib_odom.html) to calibrate the dynamics.

In addition, you should study and tune the parameters in `config/exp_slam_online_sync.yaml` to improve performance. 

### FAQ

Regarding “No Map Received” in RVIZ
/map_server node is responsible for loading a map from file and publish it as a topic, usually /map or /sim_map. This topic is a bit special in that it’s “latched”, which means the message is published once, and then, listeners to this topic will receive the last published message. 
You can still listen to this topic, but you’ll receive only once
You can do that with “ros2 topic echo /map –once”. 
With rviz, you need to configure the display correctly, inside Map, you should use the following configuration:

Topic:

* History Policy : Keep Last
* Reliability : Reliable
* Durability: Transient Local

Additionally, if the Global Options - Fixed Frame is different from the frame the map is published in, then rviz will complain “no map received” even if map is published. In that case, change the Fixed Frame configuration to the tf frame of the map topic (you may need to manually type it in), and then disable/enable Map by clicking the checkbox, you should see tha map.



