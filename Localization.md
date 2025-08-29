In this section, we will introdce the fundamentals of localization for F1TENTH, recommend several ROS 2 packages to use, and provide some quick guidance for setting them up on the racecars.

## Introduction

Localization is the process of estimating the robot's state (position and orientation) within an environment. Essentially, we are trying to answer the question: "Where am I?"

Some example usage of localization include tracking the robot's location while driving on a pre-built map, as well as Simultaneous Localization and Mapping (SLAM), where the robot has to create a map of an unknown environment, which requires knowledge of where it is located.

There are many existing methods of localization, including:
- Dead Reckoning: With a known initial pose, robot can use wheel odometry to estimate its current pose.
  - Not very accurate, and prone to increasing uncertainty and error over time.
- Scan Matching: Using LiDAR scans collected, and match data to the known map.
- Sensor Fusion: Combines odometry and LiDAR data for more accurate estimates.

## Recommended ROS 2 Packages

Below are a few packages that we recommend trying to use for localization:

- ```slam_toolbox```: This package provides simultaneous mapping and localization.
- ```nav2_amcl```: Adaptive Monte Carlo Localization (AMCL). Particle filter-based localization on a known map.

There are other localization packages such as ```robot_localization``` that you can explore, however, we highly recommend you stick to ```slam_toolbox``` and/or ```nav2_amcl```.

## Getting Started

### Install Requried Packages

Please make sure that the relevant packages are installed. On your F1TENTH car, run:

```bash
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
sudo apt install ros-humble-slam-toolbox
```

### Using Nav2

After follwoing F1TENTH bring up to launch the necessary files, we can now launch ```nav2_bringup``` with different built-in launch files such as ```slam_launch.py``` and ```localization_launch.py```.

#### Option 1: ```slam_toolbox```

Note that if you want to use a prebuilt map, the localization mode of ```slam_toolbox``` uses a pre-existing serialized pose-graph from the mapping session. Make sure you have ```.posegraph``` and ```.data``` files instead of ```.pgm``` and ```.yaml```

You can set ```mode: localization``` in the configuration file. In this mode, the map will not be updated by new scans.

#### Option 2: ```nav2_amcl```

You should have successfully generated a map of the track by following the Mapping section of this Wiki, and saved a ```.pgm``` and ```.yaml``` file.

Specify the map file by setting ```map:=$PATH_TO_YOUR_YAML_FILE$```

Note that you will likely have to tune some parameters (e.g. ```laser_max_range```, ```laser_min_range```, ```max_particles```, ```min_particles```, and etc) to make it work well with the F1TENTH
.
## Resources

Please reference these helpful resources to learn more about localization:

- [Nav2 Wiki](https://docs.nav2.org/setup_guides/sensors/mapping_localization.html)
- [RoboRacer Wiki](https://f1tenth-coursekit.readthedocs.io/en/latest/lectures/ModuleC/lecture08.html)