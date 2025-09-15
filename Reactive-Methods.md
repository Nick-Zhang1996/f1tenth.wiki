This module introduces **reactive navigation methods** for autonomous vehicles.  
Reactive methods compute the car’s control commands directly from current sensor data (e.g., LiDAR), without relying on a global map or long-horizon planning. They are lightweight, fast, and ideal for local obstacle avoidance.

In this module we focus on:
- **Follow-the-Gap Algorithm**
- **Disparity Extender** (a refinement used in F1TENTH racing)

---

## Prerequisites
- You do **not** need mapping or localization for this module.  
- You should already understand:
  - How LiDAR works.
  - How to interpret LiDAR scan output (ranges, invalid returns, angular resolution).  

---

## Follow-the-Gap

**Idea:** From a LiDAR scan, find the largest free gap between obstacles and steer through it.  

**High-level steps:**
1. Preprocess the LiDAR scan if needed (remove noise, clamp ranges).
2. Mark beams as *free* or *occupied* based on a distance threshold.
3. Identify contiguous free regions (gaps).
4. Select the best gap (e.g., largest angular width).
5. Steer toward a target point inside that gap (often the midpoint).
6. Apply smoothing and kinematic constraints to reduce oscillations.

**Design questions to consider:**
- What counts as an obstacle (distance threshold)?
- What is the minimum width of a valid gap?
- Do we steer to the midpoint or bias toward the goal direction?
- How do we handle vehicle size and nonholonomic constraints (maybe a solution is obstacle inflation)?
- How do we prevent wobbling?

---

## Disparity Extender

**Motivation:** The plain Follow-the-Gap method often causes steering oscillations when LiDAR data contains sharp disparities.  

**Approach:**
- Detect large differences between adjacent LiDAR ranges (`disparities`).
- Extend obstacles or smooth disparities to avoid spurious narrow gaps.
- Recompute gaps on the modified scan and continue as in Follow-the-Gap.

This extension was successfully used by the UNC team, winners of the **2019 F1TENTH Autonomous Racing Grand Prix** in Montreal.  
👉 Example video: [YouTube Link](https://www.youtube.com/watch?v=d5yzKPjikFM)

---

## Limitations of Reactive Methods
While reactive methods are fast and computationally efficient, they have drawbacks:
- **Open areas:** no walls or boundaries → the car may drift off-track.
- **Sharp corners:** may cause U-turns or oscillations.
- **Dead ends:** no memory or global map → prone to local minima.
- **Sensor noise:** spurious gaps may lead to unsafe decisions.

For robust navigation, reactive methods are often combined with higher-level global planners.

---

## Getting Started
1. Review LiDAR data structures (ranges, angles, resolution).
2. Implement a baseline Follow-the-Gap algorithm.
3. Test on simple tracks, visualize LiDAR + selected gap.
4. Add disparity extension and smoothing for improved stability.
5. Compare performance on complex tracks and dynamic obstacles.

---