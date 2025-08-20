# ** 🏁 Getting Started with The F1tenth Platform**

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

TODO: add a video on battery safety, beeper, and charger.

### Keep the lab clean and organized
No food is allowed in labs. There's a desk outside MK425 if you need a place for lunch. Atlanta is humid and warm, we don't want cockroaches in the lab. They will learn robotics, create a cockroach robot army, and dominate the world. Do you want cockroach overlords? 

If you used a tool, unplugged a cable, put it back where it is. Leave the lab cleaner and more organized than when you found it.
---

### Logging into the car

You can access the vehicle's onboard computer in two ways: by logging in directly or by using SSH over the lab's Wi-Fi network. You need to be familiar with both

## Direct Login

* Connect a monitor, keyboard, and mouse to the onboard computer (NVIDIA Jetson) onto the car.
* Power on the vehicle by connecting a fully charged battery, don't forget the beeper set to 3.5V.
* You will be presented with a standard Ubuntu login screen. 
* Use the credentials provided in class to log in.


## SSH (Secure Shell) Login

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
## Reading from the LIDAR
The LIDAR provides a 2D scan of the environment. The data is published to a ROS topic as a sensor_msgs/PointCloud2 message.Sample Python Code (ROS Subscriber):Here is a basic Python script using rospy to subscribe to the LIDAR data.#!/usr/bin/env python

import rospy
from sensor_msgs.msg import PointCloud2
import sensor_msgs.point_cloud2 as pc2
import numpy as np

def lidar_callback(ros_point_cloud):
    """
    Callback function for the LIDAR subscriber.
    Processes the PointCloud2 message.
    """
    # The data is a generator of points. We can convert it to a list or numpy array.
    point_list = list(pc2.read_points(ros_point_cloud, skip_nans=True, field_names=("x", "y", "z")))
    
    # Example: Print the number of points received in the scan
    rospy.loginfo(f"Received {len(point_list)} LIDAR points.")

    # You can now process the points. For example, convert to a numpy array for calculations.
    # point_array = np.array(point_list, dtype=np.float32)
    # print(point_array)


def lidar_listener():
    """
    Initializes the ROS node and subscribes to the LIDAR topic.
    """
    rospy.init_node('lidar_listener_node', anonymous=True)
    
    # The topic name may vary. Use 'rostopic list' to find the correct one.
    # Common names are '/scan', '/points', or similar.
    rospy.Subscriber('/scan', PointCloud2, lidar_callback)
    
    # Keep the node running
    rospy.spin()

if __name__ == '__main__':
    try:
        lidar_listener()
    except rospy.ROSInterruptException:
        pass
Reading from the CameraThe camera provides a video stream. To save bandwidth, the images are published as sensor_msgs/CompressedImage messages. You'll need to decompress them to use them with libraries like OpenCV.Sample Python Code (ROS Subscriber):This script subscribes to the camera topic, decompresses the image, and displays it in a window using OpenCV.#!/usr/bin/env python

import rospy
from sensor_msgs.msg import CompressedImage
import cv2
from cv_bridge import CvBridge
import numpy as np

# Instantiate CvBridge
bridge = CvBridge()

def camera_callback(ros_image_compressed):
    """
    Callback function for the camera subscriber.
    Decompresses the image and displays it.
    """
    try:
        # Decompress the image
        np_arr = np.frombuffer(ros_image_compressed.data, np.uint8)
        cv_image = cv2.imdecode(np_arr, cv2.IMREAD_COLOR)
    except Exception as e:
        rospy.logerr(e)
        return

    # Display the image
    cv2.imshow("Camera Feed", cv_image)
    cv2.waitKey(1)


def camera_listener():
    """
    Initializes the ROS node and subscribes to the camera topic.
    """
    rospy.init_node('camera_listener_node', anonymous=True)
    
    # The topic name can vary. Check 'rostopic list'.
    # It's often '/camera/image_raw/compressed' or similar.
    rospy.Subscriber('/camera/image_raw/compressed', CompressedImage, camera_callback)
    
    rospy.spin()
    cv2.destroyAllWindows()


if __name__ == '__main__':
    try:
        camera_listener()
    except rospy.ROSInterruptException:
        pass
4. ActuatorsYou can control the vehicle's movement (motor speed and steering angle) by publishing messages to a specific ROS topic. The required message type is ackermann_msgs/AckermannDriveStamped.drive.speed: Controls the forward/backward velocity of the car (in meters/second).drive.steering_angle: Controls the angle of the front wheels (in radians).Sample Python Code (ROS Publisher):This script publishes a command to drive the car forward at 1.5 m/s with a slight right turn.#!/usr/bin/env python

import rospy
from ackermann_msgs.msg import AckermannDriveStamped

def drive_publisher():
    """
    Initializes the ROS node and publishes AckermannDriveStamped messages.
    """
    rospy.init_node('drive_publisher_node', anonymous=True)
    
    # The topic name for vehicle commands is typically '/drive'
    pub = rospy.Publisher('/drive', AckermannDriveStamped, queue_size=10)
    
    rate = rospy.Rate(10) # 10hz

    # Create the message
    drive_msg = AckermannDriveStamped()
    drive_msg.header.stamp = rospy.Time.now()
    drive_msg.header.frame_id = "base_link" # Or the appropriate frame

    # Set the drive commands
    drive_msg.drive.speed = 1.5  # meters per second
    drive_msg.drive.steering_angle = -0.25 # radians, negative is right

    while not rospy.is_shutdown():
        # Update timestamp and publish
        drive_msg.header.stamp = rospy.Time.now()
        pub.publish(drive_msg)
        rospy.loginfo("Publishing drive command...")
        rate.sleep()

if __name__ == '__main__':
    try:
        drive_publisher()
    except rospy.ROSInterruptException:
        pass



