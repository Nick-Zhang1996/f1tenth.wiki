

# Getting Started with the Simulator

This tutorial walks you through setting up and running the F1TENTH simulator. 
The simulator can be used to test your mapping, localization, and planning. 
It is a crucial step in robot development and saves the trouble of working with a physical robot every time.

While the simulator can run on the Jetson, we recommend running it on your laptop for a smoother experience.

### **1\. Simulation Overview**

The simulation environment is provided by the [f1tenth\_gym\_ros](https://www.google.com/search?q=%5Bhttps://github.com/Nick-Zhang1996/f1tenth_gym_ros%5D\(https://github.com/Nick-Zhang1996/f1tenth_gym_ros\)) package. For this lab, we've made a few key modifications to the original repository to better support SLAM testing:

* **Simulated Noisy Odometry**: We've added a topic that publishes odometry data with simulated noise. This is crucial for realistically evaluating SLAM performance, as real-world odometry is never perfect.  
* **Modified TF Tree**: The transform (tf) tree structure has been altered to properly accommodate slam\_toolbox, which requires distinct map and odom frames.

### **2\. Configuration (sim.yaml)**

The primary configuration file for the simulator is located at config/sim.yaml. This file allows you to customize various parameters, including:

* **Topic Names**: Define the names for topics used by the simulator.  
* **Multi-Vehicle Support**: The simulator can support two vehicles, though this feature has not been tested.  
* **Noise Levels**: You can set the noise level for the simulated noisy odometry.



### **3\. Running the Simulator**

Follow these steps to build, launch, and control the simulated vehicle.


**1\. Install/Build the Simulator**

The simulator has two parts. An OpenAi Gym environment and a bridge node to serve as a ROS adapter. First build the gym

  ```bash
  git clone https://github.com/f1tenth/f1tenth_gym
  cd f1tenth_gym && pip3 install -e .
  ```

If you run into any problems with dependency conflict, i.e. f1tenth_gym demands an older version of some specific package, you can safely edit the `requirements.txt` to a newer version, use ">=" instead of "==" on the offending packages. This is quite common on small projects. 

Before you build, update the parameter for the path to map file. 
Go to `src/f1tenth_gym_ros/config/sim.yaml`, change the `map_path` parameter to point to the correct location. It should be `'[full workspace path]/src/f1tenth_gym_ros/maps/levine'`, or any other maps under `src/dcsl_f1tenth/dcsl_f1tenth/VipPathOptimization/maps/f1tenth_maps/maps/`

You need to rebuild after every change. If you don't want to rebuild, you can also edit the installed yaml under `f1tenth/install/f1tenth_gym_ros` directly, although the change will be overridden the next time you build.

Then build the Simulator Bridge

```bash
colcon build --packages-up-to f1tenth_gym_ros
```

You'll need to source `install/setup.bash`, and also ros's setup scripts, we assume you're familiar with these basic steps and will omit that in these wiki.

**2\. Launch the Simulator Bridge**


```bash
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

Read the output from the terminal to make sure there's no errors. If there is any, address them before continuing. 
** Read the output from the terminal to make sure there's no errors. If there is any, address them before continuing. **
** Read the output from the terminal to make sure there's no errors. If there is any, address them before continuing. **

You should see something like the following:

<img height="600" alt="sim_startup" src="https://github.com/user-attachments/assets/45cfdcd6-bc55-4912-a4eb-d61ec07ae890" />



### **3\. Understanding the TF Tree**

A critical aspect of this simulation setup is the tf tree, which defines the relationships between different coordinate frames.
Read [here](https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Introduction-To-Tf2.html) for more information on tf in ROS.

#### **The Original Problem**

The original simulator used a simple tf tree:  
map \-\> base\_link  
In this setup, the map frame (which we've renamed to sim\_map) also served as the odom frame, and the odometry was perfect (no noise). This configuration makes it impossible to test SLAM algorithms like slam\_toolbox because:

1. slam\_toolbox requires that the odom and map frames are different.  
2. slam\_toolbox needs to publish its own map frame, which would conflict with the simulator's existing map.

#### **The New Solution**

To resolve this, we need two "maps" (one ground truth from the sim, one built by SLAM) and a separate odometry frame. Our solution is the following tf tree structure:

slam\_map \-\> noisy\_odom \-\> base\_link \-\> sim\_map

**Key Names and Frames:**

* noisy\_odom: This is both the topic name for the noisy odometry messages and the name of the tf frame for that odometry.  
* sim\_map: This frame represents the ground truth map, essentially the static "world" of the simulation.  
* ego\_racecar/: This is the namespace for our vehicle. You will see it prepended to related topics and tf frames.

This structure might seem counterintuitive because the ground-truth sim\_map is a child of the robot's base\_link. However, remember that a tf tree is just a data structure. Here’s how it works in practice:

* **sim\_map \-\> base\_link**: This transform represents the **true pose** of the robot within the simulation's world. sim\_map is stationary.  
* **noisy\_odom \-\> base\_link**: This transform simulates **noisy odometry**. At each step, a small amount of noise is introduced, and this error accumulates over time, just as it would on a real robot.  
* **slam\_map \-\> noisy\_odom**: This transform is published by the SLAM algorithm (slam\_toolbox) to correct for the drift accumulated in the noisy\_odom \-\> base\_link transform.

You can view the tf frames currently published with

```bash
ros2 run tf2_tools view_frames
```
which will save the tf tree as a `.pdf` document. It should looks like the following.

<img height="300" alt="sim_frames" src="https://github.com/user-attachments/assets/b1e9dc8f-7e7b-45f6-a56b-90e64b6b4caa" />

Feel free to change the Global Options -> Fixed Frame in Rviz. It determines what's considered "fixed". If global frame is sim_map, then sim_map will stay in place as your car moves around, if `racecar/base_link` is the fixed frame, then the camera will follow the car, much like a third-person driving game. 
If the fixed frame is the right wheel, well we encourage you to try it out in the teleop experiments. 

**3\. Launch the Teleop Controller**

If you plug a controller into your laptop, you can drive the car around with 

```bash
ros2 launch dcsl_f1tenth [xbox_teleop_launch.py/logitech_teleop_launch.py]
```

depending on which joystick you use. We have both in the lab. 
This will create a node which publishes to `/joy` topic, if you're having issues echo that to ensure your joystick is working.

You can now drive the car. Press the "deadman switch` LB (top left button, adjacent to the left trigger, where your index finger is naturally placed at), then use the joystick to drive around. 

**4\. Deliverable**

Your individual simulator deliverable for this module is to switch to a different map of you liking under `src/dcsl_f1tenth/dcsl_f1tenth/VipPathOptimization/maps/f1tenth_maps/maps/`, then record a screen video of you driving the car around the track. Please hold your phone and shoot a shaking video with glare, we're educated people here, use a screen recorder.

There are a few more questions for you to answer, see HW for details. 


