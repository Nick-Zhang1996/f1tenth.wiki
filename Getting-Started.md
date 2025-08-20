# 🏁 Getting Started

Welcome to the autonomous driving course! This page provides an overview of the essential tools and concepts you'll need to master before starting the actual work. Simply reading this page is not enough, we strongly recommend you to read the cited further readings to get a deeper understanding. 

---

## 🛠 Prerequisites

Before you dive in, ensure you have a solid grasp of the following foundational skills. These topics are crucial for success in the labs and projects.

### **Linux Basics**

F1Tenth cars run on a Linux-based operating system. You should be comfortable navigating the command line.
* `cd` (change directory): Move between folders.
* `ls` (list): View files and directories in your current location.
* `mv` (move): Move or rename files and folders.
* `cp` (copy): Create a copy of a file or folder.
* `rm` (remove): Delete files or folders.
* `nano` or `vim`: Use these for quick text editing directly in the terminal.

[Linux Basics Resource](https://wiki.lib.sun.ac.za/images/c/ca/TLCL-13.07.pdf)
[Advanced Linux Resource](https://mog.dog/files/SP2019/2017%20Nemeth%20Evi%20etal%20-%20UNIX%20and%20Linux%20System%20Administration%20Handbook%5B5thED%5D_Rell.pdf)
### **Basic Networking**

Robotics involves multiple devices communicating with each other. A basic understanding of networking protocols is essential.
* **TCP (Transmission Control Protocol):** A connection-oriented protocol that guarantees reliable, ordered data delivery. It's great for applications that require high data integrity, but it has more overhead.
* **UDP (User Datagram Protocol):** A connectionless protocol that does not guarantee delivery or order. It's faster and has lower overhead, making it suitable for applications where speed is more critical than reliability, such as streaming sensor data.
* **IP Address, Subnet Mask, Broadcast, Multicast:** These are fundamental concepts for identifying devices and sending messages on a network. `ping` is a command-line tool for testing network connectivity, and `netcat` is a versatile tool for reading from and writing to network connections.
* **Resource:** [Link to a good networking resource].

### **Robot Operating System 2 (ROS2)**

ROS2 is a flexible framework for writing robot software. The car's entire software stack, from sensor drivers to control algorithms, is built using ROS2.
* **Node:** A single-purpose executable process within the ROS2 ecosystem. Each node performs a specific task, such as reading from a sensor or sending commands to a motor.
* **Topic:** A named bus over which nodes exchange messages. This publish/subscribe model allows for loose coupling between different parts of the system.
* **Service:** A request/response communication method for when you need a node to perform a specific action and receive a result, like a function call.
* **Resource:** [Link to ROS2 Humble official tutorial].

### **Python Code Standards and Libraries**

All of our code is in Python, and we follow a consistent code style to ensure readability and maintainability.
* **Code Standard:** Consistency is key for collaborative projects. We follow the [Link to Google's Python Style Guide] standard.
* **Numpy:** A fundamental library for numerical computing in Python, essential for handling arrays and matrices in robotics.
* **PDB:** The Python debugger, a critical tool for stepping through your code and finding bugs.
* **Networking:** Knowledge of Python's networking libraries is useful for custom communication protocols.
* **Basic OpenCV:** An open-source computer vision library, useful for processing images from the car's camera.

### **Git and GitHub**

Git is the version control system we use to manage our codebase. You must be comfortable with the command line.
* `git clone`: Download a repository from GitHub to your local machine.
* `git branch`: Create a new, independent line of development.
* `git fork`: Create a personal copy of a repository to make changes without affecting the original.
* `git commit`: Save a snapshot of your changes to your local history.
* `git stash`: Temporarily save changes that are not ready to be committed.
* `git rebase --interactive`: Rework a series of commits, a powerful tool for cleaning up your history.
* `git submodule`: A way to embed one Git repository inside another.
* **Resource:** [Link to Git official tutorial].

---

## 📚 Resources

* **UPenn F1Tenth Course:** The original F1Tenth course provides excellent lecture slides and resources. [Link to UPenn's F1Tenth course website].
* **Probabilistic Robotics:** A foundational text for modern robotics. [Link to Thurn's Probabilistic Robotics book].

### **Where to Find Help**

* **Google & ChatGPT/Gemini:** Start by searching online. The vast majority of problems you encounter have already been solved by someone else.
* **Slack:** Ask questions on our team's Slack channel.
* **This Wiki:** Refer to the detailed guides and tutorials here.
* **Email TAs:** For specific, complex issues.
* **Office Hours:** Attend office hours for direct help from TAs and the professor.

---

## ⚠️ Lab Safety

Our race cars are powered by **lithium polymer (LiPo)** batteries. These are high-energy-density power sources that require extreme care. **Failure to follow safety guidelines can result in fire, explosion, or serious injury.**

### **LiPo Batteries: Know the Risks**

A LiPo battery is made up of multiple cells in series (S) and parallel (P) configurations. For example, a **3S1P** battery has three cells in series and one in parallel. Each cell has a nominal voltage of 3.7V, a maximum charge voltage of 4.2V, and a minimum safe voltage of **3.5V**.

* **Overdischarging a LiPo battery below 3.5V per cell will destroy the battery and can make it dangerous to recharge.** Use the **LiPo Beeper** at all times to monitor your battery's voltage.
* **A beeper plugs into the balance port of the battery.** It will sound an alarm when any cell drops below the safe voltage threshold. Immediately stop running the car when the alarm sounds.
* **Unattended charging is extremely dangerous.** A faulty or overcharged LiPo can catch fire or explode. **Always stay in the lab while charging.**
* **Before leaving the lab, you must turn off all chargers and unplug all batteries.**
* **LiPo batteries are not internally protected.** If the positive and negative terminals short-circuit, the battery will immediately heat up and likely catch fire. **Keep loose wires and metal objects away from the terminals.**

---

## 💻 Setting Up Your Environment

### **Cloning the Repository**

Our main codebase is structured with Git submodules. These are external repositories that are embedded inside our main one. To clone everything correctly in one step, use the `--recursive` flag.

```bash
git clone --recursive [URL_to_main_repo]