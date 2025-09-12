
There are two computers you will be working on, your own (laptop), and the Nvidia Jetson computer onboard the F1tenth race car (car)

We recommend you develop on your own laptop, test things in simulations, and when you're ready, commit everything and push to your github repository, then pull that repository / branch on the car. 

Since ROS communicates between machines, the only thing that really need to be run from the car are the bring_up launch file, everything else can be run from your laptop. Make sure you set up your `ROS_DOMAIN_ID` correctly on your laptop and the car to make sure ROS can work correctly.

Below, we describe the common steps to set up the packages. On the car, the packages should already be installed by the TAs. You just need to create a new workspace named "team1_ws", then clone your repository into the workspace. 

## 💻 Setting Up Your Environment

### **Cloning the Repository**

Our main codebase is structured with Git submodules. These are external repositories that are embedded inside our main one. To clone everything correctly in one step, use the `--recursive-submodule` flag, because the submodules have nested submodules as well.

Some of the submodules are hosted on the public github.com, some are hosted on Georgia Tech's internal github (github.gatech.edu). Make sure you have access to the repos hosted on Georgia Tech's github. If you have never logged into gatech's github, log in once to initialize your account, then let the TAs know your login name (e.g. gburdell981), the TAs will manually add you. Most of the modules we include are slightly altered from their official repository, so make sure you get the right one. If you use the command below, you shouldn't have a problem.

Make sure you have studied all topics listed in the Prerequisites, otherwise some steps may not make sense.

First create a folder `team1_ws`, (if you are team 1), this will be your workspace.
From __within__ the folder,`cd team1_ws` run:

```bash
git clone --recurse-submodules https://github.com/Nick-Zhang1996/f1tenth
```

You may be prompted for your gatech passwords if you haven't set up a public key. Note that cloning via ssh/private key doesn't work on github.gatech.edu unless you are on campus network. You can use gatech's VPN or use the https URL for your remote.

Throughout the semester, the TAs may update the repo, and you'll need to sync to the latest version with 

```bash
git pull --recurse-submodules
git submodule update --init --recursive # if you haven't made any changes to the code, and just want the latest upstream
git submodule update --remote --merge --recursive # if you have local chanegs/commits and just want to merge in the upstream changes
```

The project hierarchy looks like this:

* f1tenth -> Parent, umbrella repository. This contains nothing but the specific commit of the submodules. 
* f1tenth_gym_ros: Simulator. We added features to simulate noisy dynamics to test localization algorithms.
* f1tenth_system: vesc, teleop, etc f1tenth platform specific stuff, may not build on your personal laptop, that’s fine, it only needs to work on the car.
* dcsl_f1tenth: our planner, controller, etc. This is on github.gatech.edu. Please do not share this publicly.
* autoware_auto_msgs: A package for some driving-related message types. We only use the Trajectory message. We altered the maximum length of TrajectoryPoint.

### **Installing Necessary Packages**
Most if not all of the packages needed are likely already installed on the vehicle. If not, here's an incomplete list of commonly missing packages. If you run into a dependency that we missed, please let the TAs know. Better yet, find out how to install it and suggest an edit to this wiki. 

* ros-humble-navigation2: The main ROS 2 navigation stack.ros-humble-nav2-bringup: Contains launch files to bring up the navigation stack.
* ros-humble-ackermann-msgs: Defines the message type used for controlling Ackermann steering vehicles like the F1TENTH.
* ros-humble-xacro: A tool for creating and managing complex robot description files.

To install these with aptitude, 

`sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup ros-humble-ackermann-msgs ros-humble-xacro ros-humble-tf-transformations`

Alternatively, you can use `rosdep` to install ros dependencies. 

The following command will automatically install all the dependencies listed in the package.xml files of the packages in your src directory for the humble ROS distro.

`rosdep install -i --from-path src --rosdistro humble -y`

### **Building the packages**

Now that the repo is cloned and the dependencies are installed, we can build the packages. 

Navigate to your ROS 2 workspace root.

`cd team1_ws` or whatever your workspace is called

We will use colcon to build the packages. 

`colcon build --packages-up-to dcsl_f1tenth f1tenth_gym_ros`

The `--packages-up-to` flag is for when you only want to build specific packages.
It builds the specified package and all of its dependencies within the workspace in the correct order.

If all packages built successfully, we can move on to the simulator or the car. 
