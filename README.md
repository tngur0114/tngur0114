![Suhyeok Jeon — Mobile Robotics, SLAM and Autonomous Exploration](./assets/exploration.svg)

I study how mobile robots map unfamiliar spaces and decide where to go next. I work with a **TurtleBot3 Waffle**, a 2D LiDAR, and an RGB-D camera.

### Current research

**Can depth cues help a robot choose which frontier to explore next?**

A doorway and a shallow recess can look similar on a 2D map. I’m investigating whether RGB-D observations near occlusions can help a robot tell them apart.

- **Frontier selection** — I compared two exploration strategies over 12 runs in the same simulated environment, including a method that balances expected information gain against the path length planned by Nav2.
- **3D perception** — I’m studying RGB-D mapping with RTAB-Map and comparing point cloud registration methods such as ICP, GICP, and NDT.

### Selected work

| Project | What I worked on |
|---|---|
| [ROS 2 navigation](https://github.com/tngur0114/Robotics-202534102#projects) | Tuned the robot footprint, costmaps, and MPPI controller for narrow passages. Tested recovery behaviors with Nav2 behavior trees. |
| [LiDAR obstacle avoidance](https://github.com/tngur0114/Robotics-202534102/tree/main/Project%231) | Built an ESP32-based four-wheel robot that uses LiDAR scans to avoid obstacles and escape corners. [Watch the demo](https://github.com/tngur0114/Robotics-202534102/blob/main/Project%231/assets/demo_video.mp4) |
| [On-device AI](https://github.com/tngur0114/Ondevice_boot) | Benchmarked inference on FuriosaAI RNGD and worked on data preparation for a [Korean housing deposit RAG chatbot](https://github.com/tngur0114/Ondevice_boot/tree/main/Project). |

**Tools** &nbsp; `Python` · `C++` · `ROS 2` · `Nav2` · `RTAB-Map` · `RViz2` · `Docker`
