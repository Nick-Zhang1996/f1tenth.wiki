# Autonomous Racing and Self-Driving

This wiki provides detailed instructions of the semi-guided **Autonomous Racing and Self-Driving** course offered through Georgia Tech's Vertically Integrated Project (VIP) Program for the Fall 2025 semester.

You can use the sidebar to the right for a list of topics covered.  Start with the [Prerequisites](🛠-Prerequisites)


# Syllabus


## Course Information

* **Course Title:** Autonomous Racing and Self-Driving
* **Semester:** Spring 2026
* **Credit Hours:** Variable (0-3)
* **Meeting Time:** Fridays, 1:30 PM - 2:30 PM
* **Location:**
    * **Weekly Meeting:** Montgomery Knight 325
    * **Lab:** Montgomery Knight 425
* **Meeting Format:** The weekly meetings alternate between:
    * Progress updates with student presentations.
    * TA-led instruction sessions, including bug-fixing workshops and mini-lectures on technical topics.
* **Faculty Advisor:** Prof. Panagiotis Tsiotras 
* **Graduate Teaching Assistants:**
    * Nick Zhang 
    * Amy Yao 
    * Evangelos Psomiadis 
* **Slack Channel:** You will receive an invitation on canvas to join the team's Slack channel (vip-self-driving.slack.com) after you register for the course.
* **Gatech Github Repository** While we hold this base repository and wiki on public github (github.com), the majority of the code is hosted on Georgia Tech's internal github (github.gatech.edu). You will receive instructions on how to get access to them on Canvas.

---

## Course Description

This course is a project-based, team-oriented experience that places students at the intersection of **robotics, artificial intelligence, and control systems**. Working in teams, students will design, implement, and test algorithms for autonomous driving using 1/10th scale race cars. These cars are equipped with advanced hardware, including **Hokuyo 2D LiDAR**, **Nvidia Jetson platforms**, and **ZED stereo cameras**.

Throughout the semester, teams will work toward a series of technical milestones, culminating in a final competition where their autonomous cars will race against each other. Along the way, you'll gain practical knowledge of modern autonomous systems, including **mapping, localization, planning, and control**, supported by targeted mini-lectures from the TAs.

* **Note:** This is a VIP course, and objectives, projects, and criteria are continuously updated to keep the material engaging and challenging. The goals, timelines, and deliverables outlined below are a general reference and are subject to change. For clarification, please contact the TAs or ask in the team's Slack channel.

---

## Learning Objectives

By the end of the course, students will be able to:

* Gain practical experience with **Linux, Python, and ROS2**.
* Learn to interface with sensors such as **LiDAR and cameras**.
* Understand the fundamentals of **SLAM (Simultaneous Localization and Mapping), planning, and control** for autonomous vehicles.
* Develop teamwork, communication, and project management skills.

In addition, **returning students** are expected to:

* Mentor 1-2 new students to help them achieve the basic learning objectives.
* Deep-dive into a specific technical topic (e.g., mapping, localization, planning, control) and implement improvements beyond the previous semester's best performance.

---

## Prerequisites and Recommended Skills

* Strong **Python** programming skills.
* Familiarity with the **Linux** operating system.
* Familiarity with **Git/Github** for version control.
* A working knowledge of **linear algebra and multivariable calculus**.
* Access to a personal computer capable of running **Linux/ROS2** (Ubuntu 22.04 or higher).

---

## Course Structure

This is a **project-based, team-oriented course**. Students will be organized into teams of four and assigned an autonomous Racecar/F1Tenth platform. Each team is responsible for managing its own project, coordinating tasks, and maintaining steady progress.

* **Graduate students and returning VIP students** are expected to take on leadership roles, mentoring new members and providing technical guidance.
* **New students** will follow a semi-guided learning path through fundamental robotics modules and complete tasks independently or as a team.
* **Returning students** will iterate on the previous semester's work, implementing new algorithms or improving existing ones to enhance a specific aspect of the autonomous pipeline.
* **Long-term participation** is encouraged to build continuity and allow teams to tackle increasingly ambitious goals over multiple semesters.

---

## Teams

For this semester, all returning students will form one senior team, while new students will be divided into multiple junior teams. The specific goals and grading criteria differ for each group, as detailed below.

---

## Tentative Weekly Schedule

### For New Students

* **Week 1: Overview**
    * Get an introduction to the course and an overview of the tasks. You will also gain access to resources and start reading the wiki.
* **Week 2-4: Basics**
    * Learn the fundamental tools you will use throughout the semester. This includes interacting with the car's sensors and actuators.
    * **Topics:** Lab safety, Linux basics, ROS2, Github, and code standards.
    * **Individual Deliverables:**
        * Write a ROS node for the physical car that allows it to respond to sensor data (e.g., stopping before a wall).
        * Use your laptop to issue commands to the car over a local network.
        * Complete a quiz on ROS, Linux, and Git.
* **Week 5-6: Mapping**
    * Map a race track using the car's LiDAR and `slam-toolbox`. You'll then drive the car around the track using a simple algorithm.
    * **Topics:** The "Follow the Gap" algorithm, visualizing sensor data in Rviz and the F1Tenth simulator.
    * **Deliverables:**
        * **(Individual)** Demonstrate a successful lap in the simulator using the "Follow the Gap" algorithm.
        * **(Individual)** Map a track in the simulator.
        * **(Team)** Map a physical track laid out with air ducts.
* **Week 7-8: Localization**
    * Localize the vehicle on a map using the `amcl` package.
    * **Topics:** Particle-filter-based localization, optimizing `amcl` parameters for both simulation and real-world experiments.
    * **Deliverables:**
        * **(Individual)** Localize the car in the simulator with `amcl` on a previously created map while driving manually.
        * **(Team)** On a physical track, drive the car slowly while demonstrating accurate localization in RViz.
* **Week 9-11: Planning and Control**
    * Create and follow an optimized path on a map.
    * **Topics:** Trajectory optimization with minimum curvature, and control algorithms like Pure Pursuit and Stanley.
    * **Deliverables:**
        * **(Individual)** Autonomously drive the car in the simulator, following an optimized trajectory while localizing. Your grade will be based on average lap times.
        * **(Team)** Perform the same task on a physical car and track.
* **Week 12-15: Optimize for Competition**
    * Make any necessary optimizations to beat the other teams. Your final grade will be based on lap times from the competition, which takes place before finals week.
    * **Deliverables:**
        * **(Individual)** Achieve the minimal lap time in the simulator.
        * **(Team)** Achieve the minimal lap time on the physical car and track.

---

### For Returning Students

In addition to the tasks below, each returning student will **mentor 1-3 new students** and meet with them regularly.

* **Week 1: Overview**
    * Get re-acquainted with the platform and codebase. Connect with the new students you'll be mentoring.
* **Week 2-3: Establish Baseline**
    * **Individual:** In the simulator, map a track, optimize a path, follow it, and record a baseline lap time.
    * **Team:** Do the same with the physical car, ideally starting from the best team's work from the previous semester.
* **Week 4-5: Improvement Proposals**
    * Identify potential areas for improvement in the current autonomous pipeline.
    * Choose one module or aspect to focus on and improve. This could be runtime, localization performance at high speeds, trajectory tracking accuracy, or opponent car detection.
    * Conduct benchmarking experiments in both simulation and on the physical car.
    * **Individual Deliverable:** A project proposal document that includes a literature review, a defined metric for success, a benchmark of the current performance, a "headroom" analysis to set a realistic goal, and a detailed plan for improvement.
* **Week 6-15: Iterate and Integrate**
    * Provide weekly updates on your progress and performance metrics.
    * Integrate your individual improvements with the rest of the team's work to enhance the overall lap time and stability of the car.
