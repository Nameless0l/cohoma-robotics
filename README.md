# CoHoMa: Autonomous Robotics Challenge (French Army × ENSEA)

Embedded perception and autonomy stack for **CoHoMa** (*Collaboration Homme-Machine*), the autonomous-robotics challenge organized by the French Army, in which ENSEA fields a robotic platform for environment mapping and autonomous missions.

> 📌 **Documentation repository.** The challenge codebase belongs to the team/school; this repo documents my contributions, the architecture, and the lessons learned. Photos and benchmarks are being added.

## The challenge

CoHoMa puts human-machine teaming to the test: ground robots must map an unknown environment, detect obstacles and threats, and carry out missions with minimal operator input. Our platform combines a 3D Lidar, depth cameras and GPU-accelerated vision on an embedded compute module.

## My contributions

- **Embedded C/C++ development on Nvidia Jetson**: perception nodes and hardware integration
- **On-device AI optimization**: running **YOLOv10** object detection on the Jetson GPU within the platform's power and latency budget
- **3D Lidar integration**: ingest and processing of **Velodyne VLP-16** point clouds
- **SLAM and sensor fusion**: Lidar + depth-camera fusion for localization and mapping
- **Mechanical design**: sensor mounts modeled in **Onshape**
- **Reproducible environments**: Dockerized build and deployment of the perception stack

```
VLP-16 Lidar ──┐
               ├─> Jetson (C/C++): SLAM + fusion ─> mapping / navigation
depth camera ──┤
RGB camera ────┴─> YOLOv10 (GPU) ─> detection
```

## Code

- [velodynepuck_HiRes_ros2](https://github.com/Nameless0l/velodynepuck_HiRes_ros2): Docker environment for the Velodyne VLP-16 Lidar under ROS 2 Jazzy, adapted from the work of Alfredo Gómez Mendoza and Tobit Flatscher. My changes: configuration for the Lidar model used on the platform and the topics that display the map.

## Tech stack

`C/C++` · `Nvidia Jetson` · `CUDA` · `YOLOv10` · `SLAM` · `Velodyne VLP-16` · `Python` · `Docker` · `Onshape`

## What this project taught me about Edge AI

Running detection models on an embedded GPU next to a full SLAM stack forces every trade-off that defines Edge AI: model size vs. accuracy, memory bandwidth contention, thermal throttling under sustained load, and the cost of moving data between sensors and accelerators. This is the engineering ground truth behind my specialization in on-device ML.

## Author

**Loïc Aron Mbassi Ewolo**, embedded systems & Edge AI engineer (ENSEA / École Polytechnique de Yaoundé)
Portfolio: https://loicmbassi.vercel.app
