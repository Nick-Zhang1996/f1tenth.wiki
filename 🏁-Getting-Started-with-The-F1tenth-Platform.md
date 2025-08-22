# 🏁 Getting Started with The F1tenth Platform

This section describes the basics of interacting with the F1tenth platform.
Information about car - team assignment, car status, IP address, password etc are available on the car status dashboard on canvas.

## ⚠️ Lab Safety

Our race cars are powered by **lithium polymer (LiPo)** batteries. These are high-energy-density power sources that require extreme care. **Failure to follow safety guidelines can result in fire, explosion, or serious injury.** 

<img src="https://www.dailynautica.com/wp-content/uploads/2023/04/MY-Kanga_incendio-litio-9-1.jpeg" alt="Scary picture of lithium battery fire" width="400"/>


### **LiPo Batteries: Know the Risks**

A LiPo battery is made up of multiple cells in series (S) and parallel (P) configurations. For example, the **3S1P** battery we use has three cells in series and one in parallel. Each cell has a nominal voltage of 3.7V, a maximum charge voltage of 4.2V, and a minimum safe voltage of **3.5V**. This means the battery pack has a total voltage of 12.6V when fully charged, and 10.5V when fully discharged. While you can still get power from the battery when it's below 10.5V, doing so will cause the microscopic structure in the battery to collapse and irreversibly damage the battery.

* **Overdischarging a LiPo battery below 3.5V per cell will destroy the battery and can make it dangerous to recharge.** Use the **LiPo Beeper** at all times to monitor your battery's voltage.
* **A beeper plugs into the balance port of the battery.** It will sound an alarm when any cell drops below the safe voltage threshold. Immediately stop running the car when the alarm sounds. You should verify the beeper is set at the correct voltage (3.5V) by pressing the small button on it. See the video in the end for how to do this. When the beeper goes off, immediately shut down the car and switch to a new battery.
* **Unattended charging is extremely dangerous.** A faulty or overcharged LiPo can catch fire or explode. **Always stay in the lab while charging.**
* **Don't leave the battery on the car** If you are done with your work, or need to leave for a quick lunch. Always shut down the car and physically unplog the battery. Even if the car is turned off, onboard electronics still draw power and will over discharge the battery.
* **Before leaving the lab, you must turn off all chargers and unplug all batteries.**
* **LiPo batteries are not internally protected.** If the positive and negative terminals short-circuit, the battery will immediately heat up and likely catch fire. **Keep loose wires and metal objects away from the terminals.**
* **Bulging Battery** If a battery is bulging, it means it's damaged, and has pressurized hydrogen inside the cell. Notify a TA and stop using the battery immediately.

Please watch the following video on how to use the battery charger in our lab.

[link](https://youtu.be/L4U02YelagA)

### Keep the lab clean and organized
No food is allowed in labs. There's a desk outside MK425 if you need a place for lunch. Atlanta is humid and warm, we don't want cockroaches in the lab. They will learn robotics, create a cockroach robot army, and dominate the world. Do you want cockroach overlords? 

If you used a tool, unplugged a cable, put it back where it is. Leave the lab cleaner and more organized than when you found it.
---

## Logging into the car

You can access the vehicle's onboard computer in two ways: by logging in directly or by using SSH over the lab's Wi-Fi network. You need to be familiar with both

### Direct Login

* Connect a monitor, keyboard, and mouse to the onboard computer (NVIDIA Jetson) onto the car.
* Power on the vehicle by connecting a fully charged battery, don't forget the beeper set to 3.5V.
* You will be presented with a standard Ubuntu login screen. 
* Use the credentials provided in class to log in.


### SSH (Secure Shell) Login

SSH is the most common way to access the car. It allows you to open a remote terminal from your own laptop. Our lab's Wi-Fi router uses the 192.168.10.x subnet. The IP addresses for the cars are fixed (see car status dashboard), and also labeled on the car.

* Power on the vehicle by connecting a fully charged battery, don't forget the beeper set to 3.5V.
* Make sure your laptop is connected to the lab's Wi-Fi network (see car status dashboard). It should have an ip of 192.168.10.x
* Find the IP address printed on the label attached to your assigned vehicle. It will be in the format 192.168.10.XXX.
* Open a terminal on your laptop (e.g., Terminal on macOS/Linux, or PowerShell/WSL on Windows). Use the following command to connect, replacing [IP_ADDRESS] with your car's specific IP. `ssh [USERNAME]@[IP_ADDRESS]`
* You will be prompted for password, again, find this on the car status dashboard. You can generate a pair of SHA key and avoid putting in passwords every time.

## 💻 Setting Up Your Environment

### **Cloning the Repository**

Our main codebase is structured with Git submodules. These are external repositories that are embedded inside our main one. To clone everything correctly in one step, use the `--recursive-submodule` flag, because the submodules have nested submodules as well.

Some of the submodules are hosted on the public github.com, some are hosted on Georgia Tech's internal github (github.gatech.edu). Make sure you have access to the repos hosted on Georgia Tech's github. If you have never logged into gatech's github, log in once to initialize your account, then let the TAs know your login name (e.g. gburdell981), the TAs will manually add you. Most of the modules we include are slightly altered from their official repository, so make sure you got the right one. If you use the command below, you shouldn't have a problem.

```bash
git clone --recurse-submodules https://github.com/Nick-Zhang1996/f1tenth
```

You may be prompted for passwords if you haven't set up a public key. Note that cloning via ssh/private key doesn't work on github.gatech.edu unless you are on campus network. You can use gatech's VPN or use the https url.

The project hierarchy looks like this:

* f1tenth -> Parent, master, umbrella repository. This contains nothing but the specific commit of the submodules. 
* f1tenth_gym_ros: Simulator. We added features to simulate dynamics noise to test localization algorithms.
* f1tenth_system: vesc, teleop, etc f1tenth platform specific stuff, may not build on your personal laptop, that’s fine, it only needs to work on the car.
* dcsl_f1tenth: our planner, controller, etc. This is on github.gatech.edu. Please do not share this publicly.
* autoware_auto_msgs: A package for some driving-related message types. We only use the Trajectory message. We altered the maximum length of TrajectoryPoint.

### **Installing Necessary Packages**
Most if not all of the packages needed are likely already installed on the vehicle. If not, here's an incomplete list of commonly missing packages. If you run into a dependency that we missed, please let the TAs know. Better yet, find out how to install it and suggest an edit to this wiki. 

* ros-humble-navigation2: The main ROS 2 navigation stack.ros-humble-nav2-bringup: Contains launch files to bring up the navigation stack.
* ros-humble-ackermann-msgs: Defines the message type used for controlling Ackermann steering vehicles like the F1TENTH.
* ros-humble-xacro: A tool for creating and managing complex robot description files.

To install these with aptitude, 

`sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup ros-humble-ackermann-msgs ros-humble-xacro`

Alternatively, you can use `rosdep` to install ros dependencies. 

The following command will automatically install all the dependencies listed in the package.xml files of the packages in your src directory for the humble ROS distro.

`rosdep install -i --from-path src --rosdistro humble -y`

### **Building the packages**

Now that the repo is cloned and the dependencies are installed, we can build the packages. 

Navigate to your ROS 2 workspace root.

`cd f1tenth` or whatever your workspace is called

We will use colcon to build the packages. 

`colcon build`

This will build all packages in the workspace. 
All packages should build successfully. 
(Note that this applies only to building on the Jetson. If you are building on your personal laptop, the vesc_driver package will likely fail, instead, you should only build dcsl_f1tenth and f1tenth_gym_ros. Follow instructions in the simulator page, or see instructions below on how to build specific packages.)

If you only want to build a specific package, use the `--packages-up-to` flag. 
It builds the specified package and all of its dependencies within the workspace in the correct order.

`colcon build --packages-up-to dcsl_f1tenth`

### **Bring up**

Once the packages are built, we can proceed to bring up the car. 
Bring up means starting the nodes to support the basic functionality of the F1tenth car. 
Before we do this, make sure the car's wheels are not touching the ground/desk.
Put the car on a stand. 
We don't want the car to suddenly move when it's got all the accessories connected to it. 


`ros2 launch f1tenth_stack bringup_launch.py` TODO: does brinup_launch include the joy teleop node? may need to reconfigure

This will bring the motor driver, servo controller, LIDAR, and camera online. You can verify with 

`ros2 topic list`

Among many topics, you should see `/scan`, which is the topic for the lidar. You can view the live data from the lidar with

`ros2 topic echo /scan`

You should see a continuous stream of float numbers, press Ctrl-C to stop.

Next, we will control the car with a joystick. 
Connect an Logitech joystick to the car's USB port. Note that the xbox joysticks won't work on the car.
Run the node for teleop, this will launch three nodes. One to read from the joystick and publish a `/joy` topic, the other to listen to `/joy` and publish to `/drive`.

`ros2 launch dcsl_f1tenth logitech_teleop_launch.py`

You should now be able to drive the vehicle around, on the stand. You need to a button (deadman switch), while that button is pressed, you can drive the car around. TODO: which button is it again? I forgot.

### Using the Sensors
Your F1tenth car is equipped with a LIDAR scanner and a camera. You can access data from these sensors through ROS  topics.

#### Reading from the LIDAR
The LIDAR provides a 2D scan of the environment. The data is published to a ROS topic as a `sensor_msgs/PointCloud2` message.
See below for a sample code to subscribe to the /scan topic and visualize it via plt.

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import LaserScan
import numpy as np
import matplotlib.pyplot as plt

class LaserScanVisualizer(Node):
    """
    A ROS2 node that subscribes to a LaserScan topic and visualizes the data.
    """
    def __init__(self):
        """
        Initializes the node, subscription, and plot.
        """
        super().__init__('laser_scan_visualizer')
        
        # Create a subscription to the /scan topic.
        self.subscription = self.create_subscription(
            LaserScan,
            '/scan',
            self.scan_callback,
            10)
        
        # Initialize the plot.
        plt.ion()  # Turn on interactive mode.
        self.fig, self.ax = plt.subplots()
        self.scatter = self.ax.scatter([], [])
        self.ax.set_xlim(-5, 5)
        self.ax.set_ylim(-5, 5)
        self.ax.set_aspect('equal', 'box')
        self.ax.set_title("LaserScan Visualization")
        self.ax.set_xlabel("X (m)")
        self.ax.set_ylabel("Y (m)")
        self.fig.canvas.draw()

    def scan_callback(self, msg):
        """
        Processes the LaserScan message and updates the plot.

        Args:
            msg (LaserScan): The laser scan message.
        """
        # Extract ranges and angles from the message.
        ranges = np.array(msg.ranges)
        angles = np.linspace(msg.angle_min, msg.angle_max, len(ranges))

        # Convert polar coordinates to Cartesian coordinates.
        x = ranges * np.cos(angles)
        y = ranges * np.sin(angles)

        # Update the scatter plot data.
        self.scatter.set_offsets(np.c_[x, y])

        # Redraw the plot.
        self.fig.canvas.draw()
        self.fig.canvas.flush_events()

def main(args=None):
    """
    Initializes and runs the ROS2 node.
    """
    rclpy.init(args=args)
    laser_scan_visualizer = LaserScanVisualizer()
    try:
        rclpy.spin(laser_scan_visualizer)
    except KeyboardInterrupt:
        pass
    finally:
        # Destroy the node explicitly.
        laser_scan_visualizer.destroy_node()
        rclpy.shutdown()
        plt.ioff()  # Turn off interactive mode.
        plt.show()

if __name__ == '__main__':
    main()

```


#### Reading from the Camera
The camera provides a video stream. To save bandwidth, the images are published as `sensor_msgs/CompressedImage` messages. You'll need to decompress them to use them with libraries like OpenCV.

#### Actuating the Motor and the Steering Servo

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from ackermann_msgs.msg import AckermannDriveStamped
import math
import time

class DrivePublisher(Node):
    """
    A minimal ROS 2 node that publishes drive commands.

    This node publishes AckermannDriveStamped messages to the /drive topic
    with steering angle and speed values that vary sinusoidally over time,
    creating a simple weaving motion.
    """
    def __init__(self):
        """
        Initializes the node, publisher, and a timer to trigger the publishing.
        """
        super().__init__('minimal_drive_publisher')

        # Create a publisher for the /drive topic.
        # The message type is AckermannDriveStamped, and the queue size is 10.
        self.publisher_ = self.create_publisher(AckermannDriveStamped, '/drive', 10)

        # Set the frequency for the timer (e.g., 50 Hz).
        timer_period = 1.0 / 50.0

        # Create a timer that calls the timer_callback method periodically.
        self.timer = self.create_timer(timer_period, self.timer_callback)

        # Store the start time to calculate elapsed time for the sine wave.
        self.start_time = self.get_clock().now().nanoseconds / 1e9

        self.get_logger().info('Minimal drive publisher node has been started.')
        self.get_logger().info('Publishing commands to /drive...')

    def timer_callback(self):
        """
        Callback function for the timer.
        This function is called at a fixed rate to create and publish a drive command.
        """
        # Create a new AckermannDriveStamped message.
        msg = AckermannDriveStamped()

        # Get the current time elapsed since the node started.
        elapsed_time = (self.get_clock().now().nanoseconds / 1e9) - self.start_time

        # --- Calculate varying steering angle and speed ---
        # Use a sine function to make the steering angle oscillate smoothly.
        # Amplitude: 0.4 radians (approx. 23 degrees)
        # Frequency: 0.5 Hz (a full left-to-right cycle every 2 seconds)
        steering_angle = 0.4 * math.sin(elapsed_time * math.pi)

        # Use a cosine function to vary the speed.
        # This makes the vehicle go faster when the wheels are straight.
        # Speed ranges from a base of 1.0 m/s up to 1.5 m/s.
        speed = 1.0 + 0.5 * abs(math.cos(elapsed_time * math.pi))

        # Populate the message header with the current time.
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'base_link'  # Or the appropriate frame for your robot

        # Populate the drive command with the calculated values.
        msg.drive.steering_angle = steering_angle
        msg.drive.speed = speed

        # Publish the message.
        self.publisher_.publish(msg)

        # Log the published command for debugging purposes.
        self.get_logger().info(f'Publishing: Speed={speed:.2f} m/s, Steering Angle={math.degrees(steering_angle):.2f} deg', throttle_duration_sec=1)

def main(args=None):
    """
    Main function to initialize and run the ROS 2 node.
    """
    # Initialize the rclpy library.
    rclpy.init(args=args)

    # Create an instance of the DrivePublisher node.
    minimal_drive_publisher = DrivePublisher()

    try:
        # Spin the node so its callbacks are called.
        rclpy.spin(minimal_drive_publisher)
    except KeyboardInterrupt:
        # Handle Ctrl+C to gracefully shut down.
        pass
    finally:
        # Destroy the node explicitly.
        minimal_drive_publisher.destroy_node()
        # Shutdown the rclpy library.
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

