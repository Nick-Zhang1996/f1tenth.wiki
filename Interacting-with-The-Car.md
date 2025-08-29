# 🏁 Getting Started with The F1tenth Platform

This section describes the basics of interacting with the F1tenth platform.
Information about car - team assignment, car status, IP address, password etc are available on the car status dashboard on canvas.

## ⚠️ Lab Safety

Our race cars are powered by **lithium polymer (LiPo)** batteries. These are high-energy-density power sources that require extreme care. **Failure to follow safety guidelines can result in fire, explosion, or serious injury.** 

<img src="https://www.dailynautica.com/wp-content/uploads/2023/04/MY-Kanga_incendio-litio-9-1.jpeg" alt="Scary picture of lithium battery fire" width="800"/>


### **LiPo Batteries: Know the Risks**

A LiPo battery is made up of multiple cells in series (S) and parallel (P) configurations. For example, the **3S1P** battery we use has three cells in series and one in parallel. Each cell has a nominal voltage of 3.7V, a maximum charge voltage of 4.2V, and a minimum safe voltage of **3.5V**. This means the battery pack has a total voltage of 12.6V when fully charged, and 10.5V when fully discharged. While you can still get power from the battery when it's below 10.5V, doing so will cause the microscopic structure in the battery to collapse and irreversibly damage the battery.

* **Overdischarging a LiPo battery below 3.5V per cell will destroy the battery and can make it dangerous to recharge.** Use the **LiPo Beeper** at all times to monitor your battery's voltage.
* **A beeper plugs into the balance port of the battery.** It will sound an alarm when any cell drops below the safe voltage threshold. Immediately stop running the car when the alarm sounds. You should verify the beeper is set at the correct voltage (3.5V) by pressing the small button on it. See the video in the end for how to do this. When the beeper goes off, immediately shut down the car and switch to a new battery.
* **Unattended charging is extremely dangerous.** A faulty or overcharged LiPo can catch fire or explode. **Always stay in the lab while charging.**
* **Don't leave the battery on the car** If you are done with your work, or need to leave for a quick lunch. Always shut down the car and physically unplog the battery. Even if the car is turned off, onboard electronics still draw power and will over discharge the battery.
* **Before leaving the lab, you must turn off all chargers and unplug all batteries.**
* **LiPo batteries are not internally protected.** If the positive and negative terminals short-circuit, the battery will immediately heat up and likely catch fire. **Keep loose wires and metal objects away from the terminals.**
* **Bulging Battery** If a battery is bulging, it means it's damaged, and has pressurized hydrogen inside the cell. Notify a TA and stop using the battery immediately.

Please watch the following video on how to use the battery charger and the beeper in our lab.

[link](https://youtu.be/L4U02YelagA)
[<img width="913" height="662" alt="Screenshot 2025-08-22 at 9 57 54 AM" src="https://github.com/user-attachments/assets/5ec81940-5e2c-45a5-9204-5c81a3cea434" />](https://youtu.be/L4U02YelagA)


### Keep the lab clean and organized
No food is allowed in labs. There's a desk outside MK425 if you need a place for lunch. Atlanta is humid and warm, we don't want cockroaches in the lab. They will learn robotics, create a cockroach robot army, and dominate the world. Do you want cockroach overlords? 

If you used a tool, unplugged a cable, put it back where it is. Leave the lab cleaner and more organized than when you found it.
---

## Logging into the car

You can access the vehicle's onboard computer in two ways: by logging in directly or by using SSH over the lab's Wi-Fi network. You need to be familiar with both. 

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

Prefer to use SSH whenever possible. The onboard Jetson computer costs $250, it has a lot to do already, save it the trouble of supporting a GUI.
Plus, it's difficult to keep the monitors and keyboards connected when the car is moving, which is the whole purpose of a car.

We mostly hook monitors and keyboards directly to the car because there's a network problem and we can't remotely log into it. 

### **Building**

Similar to what you did before on your laptop, you need to build `f1tenth_stack` on the car.
SSH into your car, get the `f1tenth` repo/workspace onto your car with `scp` (see FAQ if you don't know what scp is), note that you only need `src` folder, there's no need to copy over `build/, devel/`, they won't be compatible and will likely cause problems. 

Build the `f1tenth_stack`, you should already know how to do that. Don't forget to source setup.bash. 

Also, now is a good time to ensure your `ROS_DOMAIN_ID` environment variable on your laptop is the same as the car, we recommend using the car number. We've already done this for you on the car in `.bashrc` for you, but just make sure yourself. 

### **Bring up**

Once the packages are built, we can proceed to bring up the car. 

Bring up means starting the nodes to support the basic functionality of the F1tenth car. 
Before we do this, make sure the car's wheels are not touching the ground/desk.
Put the car on a stand. 
We don't want the car to suddenly move when it's got all the accessories connected to it. 
In your ssh session, run

```bash
ros2 launch f1tenth_stack remote_bringup_launch.py
```

This will bring the motor driver, servo controller, LIDAR, and camera online. You can verify with 

```bash
ros2 topic list
```

Among many topics, you should see `/scan`, which is the topic for the lidar. You can view the live data from the lidar with

```bash
ros2 topic echo /scan
```

This should work both on the car (through a new SSH session), and on your laptop directly (without sshing into the car), if not, you've misconfigured something, read ROS tutorials. 

You should see a continuous stream of float numbers,these are the range measurements from your lidar, press Ctrl-C to stop.

Next, we will control the car with a joystick, as we did in simulation. 
Make sure the car is securely on a stand and won't actually move unexpectedly. 

If you're SSHing, connect a joystick to your laptop.
(If you're working on the car directly, note that xbox joysticks won't work on the car, you have to use the wired logitech controller)

Run the node for teleop on the computer that has the joystick connected to it, this will launch two nodes. One to read from the joystick and publish a `/joy` topic, the other to listen to `/joy` and publish to `/drive`.

```bash
ros2 launch dcsl_f1tenth logitech_teleop_launch.py
```

You should now be able to drive the vehicle around, on the stand. You need to a button (deadman switch) on the LB for the xbox controller, while that button is pressed, you can drive the car around. The cars can move pretty fast so be gentle. Note that you need to be within WiFi's range for the communication to be reliable, so don't go too far. Also be mindful of people walking in the hallway. 

## Deliverable

Your deliverable for this part is to write a ROS node that reads in from some sensor (Lidar, camera), and actuates the motor / steering servo. Any project will do. This can be keep driving till the Lidar detects something in the front, or following a red circle on the camera. 

For lidar, you can test things in the simulator first, for the camera it's a little more difficult, but you can still set up your webcam. 
Take a video of what you did, answer some questions listed on HW, which I'll publish at some point. 

That's all the hand-holding I have patience for, so here's some untested code on how to use the sensors. It may or may not come from Chat GPT. FAQ at the end. 


### Using the Sensors
Your F1tenth car is equipped with a LIDAR scanner and a camera. You can access data from these sensors through ROS topics. 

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

TODO: add code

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
## FAQ

What are things that could go wrong and how to fix them? We will add to this section as we encounter more questions from students. 

#### Did you source everything?
You need to source the ros setup scripts and and your local workspace setup

#### Did you build?
After you edit a config file, that will not take effect until you build it. ROS reads from the `install/` path instead of your source code path. 

#### Are you actually running what you think you're running? 
Sometimes people put `source install/setup.bash` for a particular workspace under `.bashrc`, which is run when you start the terminal, if that's not your workspace, that could be an issue for you. Use `ros2 pkg prefix pkg_name` to check where ros is finding that package. 

#### Useful tools
`scp` allows you to copy a file between your laptop and the car with ssh, it works like this

```bash
scp [-r] username@192.168.10.x:~/path/to/your/file/on/car /address/on/your/laptop
```
Often your car doesn't have access to the internet because its only wifi interface is connected to the lab wifi, but your computer may have multiple network interfaces that can connect both to the car (use an ethernet cable to connect your laptop to the router), and internet (use your laptop's wireless interface for eduroam). Using `scp` avoids the hassle of having to switch network on the car just to download some files. 
