## 🛠 Prerequisites

Welcome to the autonomous driving course! This page provides an overview of the essential tools and concepts you'll need to master before starting the actual work. This page only means to serve as a guidance to the topics to learn. Simply reading this page is not enough, the provided furthur readings are necessary to get sufficient depth of knowledge. You're welcomed to use google or chatgpt to help you understand these topics. 

### **Linux Basics**

We work in Linux, more specifically Ubuntu. You need a laptop that runs Ubuntu (22.04+). The onboard computer for the F1tenth also runs on a Linux-based operating system. You __may__ be able to get ROS working on a Macbook or Windows computer, but the TAs can't help you if there's an OS related perculiarity. We recommend you dual-boot with Ubuntu and be done with it. 

You should be comfortable navigating the command line in Linux, `bash` is the recommended and default terminal to use.
* `cd` (change directory): Move between folders.
* `ls` (list): View files and directories in your current location.
* `mv` (move): Move or rename files and folders.
* `cp` (copy): Create a copy of a file or folder.
* `rm` (remove): Delete files or folders.
* `nano` or `vim`: Use these for quick text editing directly in the terminal.
* `ping` `tcpdump` and `ip addr` or `ifconfig` for basic network debugging.
* `netcat` to sending TCP/UDP packages for testing.
* `pip` to install python packages.
* `ufw` to configure the ubuntu firewall.


[Linux Basics](https://wiki.lib.sun.ac.za/images/c/ca/TLCL-13.07.pdf)

[Another good reference](https://mog.dog/files/SP2019/2017%20Nemeth%20Evi%20etal%20-%20UNIX%20and%20Linux%20System%20Administration%20Handbook%5B5thED%5D_Rell.pdf)

### **Basic Networking**

Robotics involves multiple devices communicating with each other. A basic understanding of the basic concepts in networking is essential. Students often run into network configuration problems, without a good understanding of how each component works together, these problems are difficult to triage and can be very frustrating. 

* **TCP (Transmission Control Protocol):** A connection-oriented protocol that guarantees reliable, ordered data delivery. It's great for applications that require high data integrity, but it has more overhead.
* **UDP (User Datagram Protocol):** A connectionless protocol that does not guarantee delivery or order. It's faster and has lower overhead, making it suitable for applications where speed is more critical than reliability, such as streaming sensor data.
* **IP Address, Subnet Mask, Broadcast, Multicast:** These are fundamental concepts for identifying devices and sending messages on a network. `ping` is a command-line tool for testing network connectivity, and `netcat` is a versatile tool for reading from and writing to network connections. Notably, ROS uses multicast for some part of its communication, which is tricky to set up on some systems. 
* **Resource:** I'm still looking for a good comprehensive intro without getting into too much details. For now, google/gemini/chatgpt your way through these topics. [A basic tutorial on networking](https://www.digitalocean.com/community/tutorials/an-introduction-to-networking-terminology-interfaces-and-protocols).

### **Robot Operating System 2 (ROS2)**

ROS2 is a flexible framework for writing robot software. The car's entire software stack, from sensor drivers to control algorithms, is built using ROS2. There are many releases/versions of ROS, we use the Humble version.
* **Node:** A single-purpose executable process within the ROS2 ecosystem. Each node performs a specific task, such as reading from a sensor or sending commands to a motor.
* **Topic:** A named bus over which nodes exchange messages. This publish/subscribe model allows for loose coupling between different parts of the system.
* **Service:** A request/response communication method for when you need a node to perform a specific action and receive a result, like a function call.
* **Resource:** [ROS official tutorial](https://docs.ros.org/en/humble/Tutorials.html) You should follow all the tutorial till intermediate, don't just read, actually do all the simulations.

### **Python Code Standards and Libraries**

Most of our code is in Python, and we (are trying to) follow a consistent code style to ensure readability and maintainability.
* **Code Standard:** Consistency is key for collaborative projects. We follow the Google's standard [here](https://google.github.io/styleguide/pyguide.html) Learn to use `pylint` and `pyformat` to cleanup your code.
* **Execution** We don't use colab or ipython notebook. You should be familiar with writing, debugging, and executing python scripts locally on the command line.
* **Numpy:** A fundamental library for numerical computing in Python, essential for handling arrays and matrices in robotics.
* **PDB:** The Python debugger, a critical tool for stepping through your code and finding bugs.
* **Networking:** Knowledge of Python's networking libraries is useful for custom communication protocols. Learn to send/receive TCP and UDP packets.
* **Basic OpenCV:** An open-source computer vision library, useful for processing images from the car's camera.

Chances are you're already familiar with most of these, learn each topic to the point of the basic tutorials.

### **Git and GitHub**

Git is the version control system we use to manage our codebase. You must be comfortable with git's command line usage. Here are some basic commands we use daily.
* `git clone`: Download a repository from GitHub to your local machine.
* `git branch`: Create a new, independent line of development.
* `git fork`: Create a personal copy of a repository to make changes without affecting the original.
* `git commit`: Save a snapshot of your changes to your local history.
* `git stash`: Temporarily save changes that are not ready to be committed.
* `git rebase --interactive`: Rework a series of commits, a powerful tool for cleaning up your history.
* `git submodule`: A way to embed one Git repository inside another.
* **Resource:** [here](https://git-scm.com/docs/gittutorial) is a good commmunity-contributed tutorial, and [here](https://docs.github.com/en/get-started) is github's own tutorial, which covers more topics.

---

## 📚 Resources

* **UPenn F1Tenth Course:** The original F1Tenth course provides excellent lecture slides and resources, we loosely follow their topics with some twists. [Link](https://roboracer.ai/learn).
* **Probabilistic Robotics:** A foundational text for modern robotics by the famous Sebastian Thrun. [link](https://docs.ufpr.br/~danielsantos/ProbabilisticRobotics.pdf).

### **Where to Find Help**

* **Google & ChatGPT/Gemini:** Start by searching online. The vast majority of problems you encounter have already been solved by someone else.
* **Slack:** Ask questions on our team's Slack channel.
* **This Wiki:** Refer to the guides and tutorials here, it's being actively updated as of 2025.
* **Email TAs:** For specific, complex issues.
* **Office Hours:** Attend office hours for direct help from TAs and the professor. Check with the TAs on availability, chances are someone is on the lab or an office on the same floor.

### **LLM Policy**
We understand LLMs like ChatGPT and Gemini are great, and to the extent allowed by school policy, we don't mind you using them. You can ask questions or even generate code with them for your project/assignments, if the university-wide policy allows you to. We do require that you __own__ the code. That is, you have carefully read and fully understand what the code you use is doing. We will even quiz you on your own code, if you can't answer basic questions about your code, that will significantly impact your grade, we will consider giving you a zero or ask you to drop the course. In short, so long as LLM's involvement in your project is invisible to the TAs, in that we can't distinguish whether you or LLM wrote the code because you understand the code well enough that we believe you could totally reproduce it if needed, then it's fine.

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