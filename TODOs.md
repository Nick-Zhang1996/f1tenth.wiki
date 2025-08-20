# **F1TENTH VIP Wiki**

## **🏠 Home**

Welcome to the Vertically Integrated Projects (VIP) for F1TENTH\! This program is an opportunity to get hands-on experience with autonomous racing platforms. Here, you'll learn about the core concepts of robotics, from perception to control.

**How to Get Involved:**

* Attend weekly meetings and lab sessions.  
* Engage with your team and contribute to the project goals.  
* Don't hesitate to ask questions and experiment.

## **🚀 Getting Started**

### **Prerequisites**

Before you begin, you should have a foundational understanding of the following:

* **Linux Basics:** Navigating the terminal, file system management, and basic commands.  
* **ROS 2:** Core concepts like nodes, topics, messages, and services.  
* **Python:** Familiarity with programming fundamentals and adherence to standard coding practices.  
* **Networking:** Basic concepts of IP addresses and SSH.  
* **Git:** Version control basics, including cloning, committing, pushing, and pulling.

### **Setup**

1. **Clone the repositories:** Get the necessary code from our version control system.  
2. **Install dependencies:** Run the installation scripts to set up the required libraries and packages.  
3. **Configure your environment:** Ensure your ROS 2 workspace is correctly set up and sourced.

### **Resources & Where to Find Help**

If you get stuck, use these resources in the following order:

1. **Google & ChatGPT:** For general questions and quick troubleshooting.  
2. **Slack & This Wiki:** For project-specific information and team communication.  
3. **Email TAs & Office Hours:** For more in-depth questions and guidance.

## **🏎️ Interacting with the F1TENTH Platform**

### **Logging On**

Connect to the vehicle's onboard computer using SSH. Make sure you are on the correct network.

### **Lab Safety & Vehicle Status**

* **Mind the battery charge\!** Always check the battery level before and after use. A low battery can cause unexpected behavior.  
* **Vehicle Status and Assignment:** Check the shared spreadsheet to see which vehicle you are assigned to and its current status. \[Link to Excel Sheet\]

### **Sensors**

* **LIDAR:** Learn how to read LaserScan messages to perceive the environment.  
* **Camera:** Access the image stream to implement vision-based algorithms.

### **Actuators**

* **Motor and Steering:** Publish AckermannDriveStamped messages to the /drive topic to control the vehicle's speed and steering angle.

## **🗺️ Core Concepts**

### **Mapping**

* **Theory:** Review the slides on Simultaneous Localization and Mapping (SLAM).  
* **Implementation:** Use the provided launch script for slam-toolbox to generate a map of the environment.  
* **Things to Tweak:** Experiment with the slam-toolbox parameters to improve map quality.

### **Localization**

* **Theory:** Understand the principles of Adaptive Monte Carlo Localization (AMCL) from the slides.  
* **Implementation:** Use the AMCL launch script to localize the vehicle within a pre-existing map.

### **Path Optimization**

* **Theory:** Read the provided research paper on path planning and optimization techniques.  
* **Implementation:** Use the provided scripts to generate and refine a race line for the track.

### **Control**

* **Pure Pursuit:** A geometric path tracking algorithm.  
* **Stanley Controller:** A controller that minimizes both heading and lateral error.