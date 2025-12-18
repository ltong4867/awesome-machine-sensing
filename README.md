# Awesome Machine Sensing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A comprehensive curated list of awesome machine sensing resources, tools, frameworks, and research for robotics, autonomous systems, and perception.

Machine sensing encompasses the technologies and methods that enable machines to perceive and understand their environment through various sensing modalities. This list covers traditional and emerging sensing technologies, along with the software, datasets, and research that power modern autonomous systems.

## Contents

- [Sensing Technologies](#sensing-technologies)
  - [Simulation Platforms](#simulation-platforms)
  - [LiDAR Technologies & Tools](#lidar-technologies--tools)
  - [Radar & Terahertz Sensing](#radar--terahertz-sensing)
  - [Neuromorphic Vision & Event Cameras](#neuromorphic-vision--event-cameras)
  - [Tactile Sensing](#tactile-sensing)
  - [Acoustic & Ultrasonic Sensing](#acoustic--ultrasonic-sensing)
  - [Thermal & Infrared Imaging](#thermal--infrared-imaging)
  - [mmWave Radar Sensing](#mmwave-radar-sensing)
  - [Depth Cameras & 3D Sensing](#depth-cameras--3d-sensing)
  - [WiFi & RF Sensing](#wifi--rf-sensing)
  - [IMU & Magnetic Sensors](#imu--magnetic-sensors)
  - [Hyperspectral Imaging](#hyperspectral-imaging)
- [Robotics & Autonomy](#robotics--autonomy)
  - [Localization & SLAM](#localization--slam)
  - [Autonomous Navigation](#autonomous-navigation)
  - [Path & Motion Planning](#path--motion-planning)
  - [Robot Manipulation & Grasping](#robot-manipulation--grasping)
  - [Behavior Trees & State Machines](#behavior-trees--state-machines)
  - [Robot Learning & Control](#robot-learning--control)
  - [Drone & UAV Systems](#drone--uav-systems)
  - [Multi-Robot & Swarm Systems](#multi-robot--swarm-systems)
- [Supporting Technologies](#supporting-technologies)
  - [Perception Datasets](#perception-datasets)
  - [Edge AI & Embedded Vision](#edge-ai--embedded-vision)
  - [Sensor Fusion & Multi-Modal Perception](#sensor-fusion--multi-modal-perception)
  - [Research Papers & Publications](#research-papers--publications)
- [Industry Trends 2025](#industry-trends-2025)
- [Contributing](#contributing)

## Sensing Technologies

### Simulation Platforms

Simulation platforms enable testing and development of sensing and perception systems in virtual environments.

| Platform | Description | Key Features |
|----------|-------------|--------------|
| [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim) | Photorealistic simulation platform for robotics | RTX ray tracing, physics simulation, sensor modeling |
| [NVIDIA Isaac Gym](https://developer.nvidia.com/isaac-gym) | High-performance GPU-based physics simulation | Reinforcement learning, parallel environments |
| [Gazebo](https://github.com/gazebosim/gz-sim) | Open-source robotics simulator | ROS integration, plugin architecture, physics engines |
| [CARLA](https://github.com/carla-simulator/carla) | Open-source autonomous driving simulator | Urban environments, sensor suite, weather simulation |
| [MuJoCo](https://github.com/deepmind/mujoco) | Physics engine for robotics and biomechanics | Fast contact dynamics, optimal control |
| [PyBullet](https://github.com/bulletphysics/bullet3) | Python bindings for Bullet physics | Robot simulation, RL integration |
| [Webots](https://github.com/cyberbotics/webots) | Open-source robot simulator | Multi-platform, ROS compatible |
| [AirSim](https://github.com/microsoft/AirSim) | Open-source simulator for drones and cars | Unreal Engine based, hardware-in-loop |
| [LGSVL Simulator](https://github.com/lgsvl/simulator) | Unity-based autonomous vehicle simulator | Sensor models, bridge to AD stacks |
| [OpenRAVE](https://github.com/rdiankov/openrave) | Environment for motion planning | Manipulation planning, collision detection |

### LiDAR Technologies & Tools

LiDAR (Light Detection and Ranging) uses laser pulses to measure distances and create 3D point clouds.

#### Hardware Innovations

**Solid-State LiDAR**
- [Luminar Iris](https://www.luminartech.com/) - Automotive-grade solid-state LiDAR
- [Innoviz One](https://innoviz.tech/) - MEMS-based solid-state LiDAR
- [Aeva 4D LiDAR](https://www.aeva.com/) - FMCW technology with instant velocity

**4D FMCW LiDAR**
- Measures range, azimuth, elevation, and velocity simultaneously
- Immune to interference from other LiDAR systems
- Better performance in adverse weather

**Quantum Flash LiDAR**
- [Ouster Digital Flash LiDAR](https://ouster.com/) - High-resolution 360° sensors
- Solid-state reliability with spinning performance

#### Point Cloud Processing Libraries

| Library | Language | Description | GitHub |
|---------|----------|-------------|--------|
| PCL | C++ | Point Cloud Library - comprehensive toolkit | [PointCloudLibrary/pcl](https://github.com/PointCloudLibrary/pcl) |
| Open3D | C++/Python | Modern library for 3D data processing | [isl-org/Open3D](https://github.com/isl-org/Open3D) |
| PDAL | C++/Python | Point Data Abstraction Library | [PDAL/PDAL](https://github.com/PDAL/PDAL) |
| CloudCompare | C++ | 3D point cloud processing software | [CloudCompare/CloudCompare](https://github.com/CloudCompare/CloudCompare) |
| pyntcloud | Python | Python library for point clouds | [daavoo/pyntcloud](https://github.com/daavoo/pyntcloud) |
| cilantro | C++ | Lean and efficient library | [kzampog/cilantro](https://github.com/kzampog/cilantro) |
| PyTorch3D | Python | 3D deep learning with PyTorch | [facebookresearch/pytorch3d](https://github.com/facebookresearch/pytorch3d) |
| Kaolin | Python | PyTorch library for 3D deep learning | [NVIDIAGameWorks/kaolin](https://github.com/NVIDIAGameWorks/kaolin) |

#### LiDAR SLAM Libraries

- [LeGO-LOAM](https://github.com/RobustFieldAutonomyLab/LeGO-LOAM) - Lightweight and Ground-Optimized LiDAR Odometry and Mapping
- [LIO-SAM](https://github.com/TixiaoShan/LIO-SAM) - Tightly-coupled Lidar Inertial Odometry via Smoothing and Mapping
- [FAST-LIO](https://github.com/hku-mars/FAST_LIO) - Fast LiDAR-Inertial Odometry
- [LOAM](https://github.com/laboshinl/loam_velodyne) - LiDAR Odometry and Mapping in Real-time
- [A-LOAM](https://github.com/HKUST-Aerial-Robotics/A-LOAM) - Advanced implementation of LOAM
- [Cartographer](https://github.com/cartographer-project/cartographer) - Google's SLAM library with LiDAR support
- [HDL Graph SLAM](https://github.com/koide3/hdl_graph_slam) - 3D SLAM using graph optimization

### Radar & Terahertz Sensing

Radar sensing provides robust perception in challenging weather conditions.

#### Automotive Radar Types

| Type | Frequency | Range | Application |
|------|-----------|-------|-------------|
| Long Range Radar (LRR) | 76-81 GHz | 250m+ | Adaptive cruise control |
| Medium Range Radar (MRR) | 76-81 GHz | 100m | Cross traffic, blind spot |
| Short Range Radar (SRR) | 24 GHz | 30m | Parking assistance |

#### Terahertz Sensing

- **Teradar Breakthrough** - Combines advantages of radar and LiDAR
  - Penetrates fog, rain, and dust like radar
  - High resolution like LiDAR
  - Emerging technology with potential for autonomous vehicles

#### Radar Processing Libraries

- [OpenRadar](https://github.com/PreSenseRadar/OpenRadar) - Open-source automotive radar processing
- [Radar Ghost Dataset](https://github.com/flkraus/ghosts) - Radar ghost detection research
- [RadarSLAM](https://github.com/keenan-burnett/yeti_radar_odometry) - SLAM with automotive radar
- [OpenRadar](https://github.com/lukexyz/OpenRadar) - Radar signal processing toolkit
- [cfar](https://github.com/kristianmk/cfar) - CFAR detection algorithms
- [MMRadar](https://github.com/nesl/mmRadar) - mmWave radar for activity recognition

### Neuromorphic Vision & Event Cameras

Event cameras capture changes in brightness asynchronously with microsecond resolution and high dynamic range.

#### Hardware Vendors

- **[Prophesee](https://www.prophesee.ai/)** - Metavision sensors
  - High-speed event detection
  - Low latency and power consumption
- **[iniVation](https://inivation.com/)** - DVS and DAVIS cameras
  - Dynamic Vision Sensors
  - Combined event and frame cameras

#### Event Camera Software

| Software | Description | GitHub |
|----------|-------------|--------|
| Metavision SDK | Prophesee's development kit | [prophesee-ai/openeb](https://github.com/prophesee-ai/openeb) |
| ESIM | Event camera simulator | [uzh-rpg/rpg_esim](https://github.com/uzh-rpg/rpg_esim) |
| V2E | Video to Events converter | [SensorsINI/v2e](https://github.com/SensorsINI/v2e) |
| Tonic | Event-based dataset library | [neuromorphs/tonic](https://github.com/neuromorphs/tonic) |
| DV Processing | iniVation processing library | [inivation/dv-processing](https://github.com/inivation/dv-processing) |
| Event-Based Vision Resources | Community resources | [uzh-rpg/event-based_vision_resources](https://github.com/uzh-rpg/event-based_vision_resources) |

#### Event Camera Applications

- High-speed robotics and drones
- Automotive safety systems
- Surveillance in challenging lighting
- Space applications
- Neuromorphic computing

### Tactile Sensing

Tactile sensors provide robots with sense of touch for manipulation tasks.

#### Vision-Based Tactile Sensors

| Sensor | Institution | Key Features | GitHub |
|--------|-------------|--------------|--------|
| GelSight | MIT | High-resolution contact geometry | [gelsight/gelsight_driver](https://github.com/gelsight/gelsight_driver) |
| DIGIT | Meta AI | Compact vision-based tactile sensor | [facebookresearch/digit-interface](https://github.com/facebookresearch/digit-interface) |
| GelSlim | MIT | Slim design for confined spaces | [mcubelab/gelslim](https://github.com/mcubelab/gelslim) |
| Insight | Facebook | Multi-modal tactile sensor | - |

#### Neuromorphic Tactile Sensing

- Event-based tactile sensors with microsecond response
- Low power consumption for continuous monitoring
- Sparse data representation

#### Software Libraries

- [PyTouch](https://github.com/facebookresearch/PyTouch) - Meta's tactile sensing library
- [Tactile-Gym](https://github.com/ac-93/tactile_gym) - RL environments for tactile manipulation
- [TacTip](https://github.com/Workshops-on-Tactile-Robotics/TacTip) - Biomimetic optical tactile sensor

### Acoustic & Ultrasonic Sensing

Sound-based sensing for ranging, imaging, and environmental perception.

#### Hardware & Systems

- **[Sonair ADAR](https://sonair.io/)** - 3D ultrasonic airborne sensor
  - Alternative to optical sensors in harsh conditions
  - Works in dusty, foggy environments
  
- **SonicSense** - Ultrasonic sensing for gesture recognition
  - Non-contact interface
  - Privacy-preserving

#### Applications

- Obstacle avoidance for mobile robots
- Liquid level sensing
- Material classification
- Non-destructive testing
- Proximity detection

#### Software Libraries

- [pyaudio](https://github.com/jleb/pyaudio) - Python audio processing
- [librosa](https://github.com/librosa/librosa) - Audio and music analysis
- [aubio](https://github.com/aubio/aubio) - Audio analysis toolkit
- [Essentia](https://github.com/MTG/essentia) - Audio analysis library

### Thermal & Infrared Imaging

Thermal cameras detect infrared radiation for temperature measurement and night vision.

#### Hardware Vendors

| Vendor | Product Lines | Key Features |
|--------|---------------|--------------|
| [FLIR](https://www.flir.com/) | Lepton, Boson, Tau 2 | Industry leader, various formats |
| [Seek Thermal](https://www.thermal.com/) | Compact, CompactPRO | Smartphone-compatible, affordable |
| [Optris](https://www.optris.com/) | PI series | Industrial applications |
| [InfraTec](https://www.infratec.eu/) | ImageIR, VarioCAM | High-resolution systems |

#### Thermal Datasets

- [FLIR ADAS Dataset](https://www.flir.com/oem/adas/adas-dataset-form/) - Thermal images for autonomous driving
- [OSU Color-Thermal Dataset](http://vcipl-okstate.org/pbvs/bench/) - RGB-thermal pairs
- [KAIST Multispectral Dataset](https://github.com/SoonminHwang/rgbt-ped-detection) - Pedestrian detection

#### Applications

- Night vision for autonomous vehicles
- Search and rescue
- Building inspection
- Wildlife monitoring
- Medical diagnostics
- Industrial quality control

### mmWave Radar Sensing

Millimeter-wave radar for fine-grained sensing applications.

#### Development Kits

| Kit | Vendor | Applications | Details |
|-----|--------|--------------|---------|
| IWR1443 | Texas Instruments | General purpose | 76-81 GHz, 4 RX, 3 TX |
| IWR6843 | Texas Instruments | 3D sensing | On-chip processing |
| AWR1843 | Texas Instruments | Automotive | AEC-Q100 qualified |
| BGT60TR13C | Infineon | 60 GHz | Human presence detection |

#### Applications

- **Gesture Recognition**
  - Touchless interfaces
  - Smart home control
  - In-vehicle gesture control
  
- **Vital Signs Monitoring**
  - Heart rate detection
  - Respiration monitoring
  - Sleep tracking
  - Non-contact medical monitoring

- **Occupancy Detection**
  - Smart buildings
  - Energy management
  - Security systems

#### Software & Tools

- [TI mmWave SDK](https://www.ti.com/tool/MMWAVE-SDK) - Development toolkit
- [mmWave Studio](https://www.ti.com/tool/MMWAVE-STUDIO) - Visualization and debugging
- [pymmw](https://github.com/m6c7l/pymmw) - Python interface for TI radar
- [mmWave-Demo-Visualizer](https://github.com/ibaiGorordo/mmWave-Demo-Visualizer) - Data visualization

### Depth Cameras & 3D Sensing

Depth cameras capture 3D information for scene understanding.

#### Technology Comparison

| Technology | Principle | Range | Accuracy | Outdoor | Examples |
|------------|-----------|-------|----------|---------|----------|
| Time-of-Flight (ToF) | Measure light travel time | 0.5-5m | Medium | Limited | Azure Kinect, PMD |
| Structured Light | Project pattern, measure distortion | 0.5-3m | High | No | Kinect v1, RealSense |
| Stereo Vision | Triangulation from two cameras | 1-10m+ | Medium | Yes | ZED, RealSense D400 |
| LiDAR | Laser scanning | 1-100m+ | High | Yes | Velodyne, Ouster |

#### Popular Depth Cameras

**Intel RealSense Series**
- [D435/D455](https://www.intelrealsense.com/) - Stereo depth cameras
- [L515](https://www.intelrealsense.com/lidar-camera-l515/) - LiDAR camera
- [T265](https://www.intelrealsense.com/tracking-camera-t265/) - Tracking camera
- [librealsense](https://github.com/IntelRealSense/librealsense) - SDK and tools

**Microsoft Azure Kinect**
- [Azure Kinect DK](https://azure.microsoft.com/en-us/services/kinect-dk/)
- ToF depth camera with 1 MP resolution
- [Azure Kinect SDK](https://github.com/microsoft/Azure-Kinect-Sensor-SDK)

**Stereolabs ZED**
- [ZED 2/2i](https://www.stereolabs.com/) - Stereo cameras with neural depth
- Built-in IMU and neural processing
- [ZED SDK](https://github.com/stereolabs/zed-examples)

**Orbbec**
- [Astra Series](https://www.orbbec.com/) - Affordable depth cameras
- OpenNI compatible

#### Software Libraries

- [DepthAI](https://github.com/luxonis/depthai) - Spatial AI platform
- [OpenNI2](https://github.com/occipital/OpenNI2) - Framework for depth sensors
- [libfreenect2](https://github.com/OpenKinect/libfreenect2) - Kinect v2 driver

### WiFi & RF Sensing

WiFi and RF signals can sense human activity, localization, and environmental changes.

#### CSI-Based Activity Recognition

**Channel State Information (CSI)** captures fine-grained wireless signal variations.

- [Nexmon CSI](https://github.com/seemoo-lab/nexmon_csi) - Extract CSI on commercial WiFi chips
- [Linux 802.11n CSI Tool](https://github.com/dhalperi/linux-80211n-csitool) - Intel WiFi CSI extraction
- [ESP32-CSI-Tool](https://github.com/StevenMHernandez/ESP32-CSI-Tool) - CSI on ESP32

#### Applications

- Human activity recognition
- Gesture recognition
- Fall detection
- Occupancy sensing
- Through-wall imaging
- Indoor localization

#### UWB Positioning

**Ultra-Wideband (UWB)** provides centimeter-level positioning.

- [DecaWave (Qorvo) DW1000/DW3000](https://www.qorvo.com/) - UWB chips
- Apple U1 chip - UWB in iPhones
- [pozyx](https://www.pozyx.io/) - UWB positioning system
- [Sewio](https://www.sewio.net/) - Industrial UWB RTLS

### IMU & Magnetic Sensors

Inertial Measurement Units combine accelerometers, gyroscopes, and magnetometers.

#### Popular IMU Modules

| Module | DOF | Features | Communication |
|--------|-----|----------|---------------|
| MPU6050 | 6-axis | Accelerometer + Gyro | I2C |
| MPU9250 | 9-axis | Adds magnetometer | I2C/SPI |
| BNO055 | 9-axis | On-chip sensor fusion | I2C/UART |
| ICM-20948 | 9-axis | Low power, high accuracy | I2C/SPI |
| BMI088 | 6-axis | Automotive grade | I2C/SPI |
| LSM6DS3 | 6-axis | Low power | I2C/SPI |
| ADIS16470 | 6-axis | Industrial/military | SPI |

#### Sensor Fusion Algorithms

- [Madgwick Filter](https://github.com/arduino-libraries/MadgwickAHRS) - Efficient IMU orientation filter
- [Mahony Filter](https://github.com/PaulStoffregen/MahonyAHRS) - Complementary filter approach
- [EKF (Extended Kalman Filter)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) - Probabilistic state estimation
- [UKF (Unscented Kalman Filter)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) - Handles non-linear systems
- [robot_localization](https://github.com/cra-ros-pkg/robot_localization) - ROS-based sensor fusion

#### Applications

- Drone stabilization
- Robot odometry
- Gesture recognition
- Motion capture
- Dead reckoning navigation
- Attitude estimation

### Hyperspectral Imaging

Hyperspectral cameras capture hundreds of narrow spectral bands for material identification.

#### Hardware Vendors

- **[Specim](https://www.specim.fi/)** - Airborne and industrial systems
- **[Headwall Photonics](https://www.headwallphotonics.com/)** - Hyperspectral sensors
- **[Resonon](https://resonon.com/)** - Compact imaging spectrometers
- **[IMEC](https://www.imec-int.com/)** - Snapshot hyperspectral cameras

#### Applications

**Agriculture**
- Crop health monitoring
- Disease detection
- Yield prediction
- Soil analysis
- Precision agriculture

**Medical**
- Tissue characterization
- Cancer detection
- Surgical guidance
- Wound assessment

**Industrial**
- Quality control
- Material sorting
- Food safety inspection
- Recycling automation

#### Software Libraries

- [Spectral Python (SPy)](https://github.com/spectralpython/spectral) - Hyperspectral image processing
- [PySptools](https://github.com/ctherien/pysptools) - Hyperspectral processing toolbox
- [ENVI](https://www.l3harrisgeospatial.com/Software-Technology/ENVI) - Commercial software
- [SpectraGryph](https://www.effemm2.de/spectragryph/) - Spectroscopy software

#### Datasets

- [Indian Pines](http://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes) - Agricultural scene
- [Pavia University](http://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes) - Urban hyperspectral
- [Salinas](http://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes) - Vegetables and crops

## Robotics & Autonomy

### Localization & SLAM

Simultaneous Localization and Mapping (SLAM) enables robots to build maps while tracking their position.

#### Visual SLAM

| System | Type | Features | GitHub |
|--------|------|----------|--------|
| ORB-SLAM3 | Monocular/Stereo/RGB-D | Multi-map, IMU integration | [UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) |
| VINS-Mono | Monocular+IMU | Robust VIO system | [HKUST-Aerial-Robotics/VINS-Mono](https://github.com/HKUST-Aerial-Robotics/VINS-Mono) |
| VINS-Fusion | Multi-sensor | Stereo+IMU support | [HKUST-Aerial-Robotics/VINS-Fusion](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion) |
| Kimera | Multi-sensor | Semantic SLAM | [MIT-SPARK/Kimera](https://github.com/MIT-SPARK/Kimera) |
| OpenVSLAM | Monocular/Stereo | Versatile visual SLAM | [xdspacelab/openvslam](https://github.com/xdspacelab/openvslam) |
| SVO | Monocular | Semi-direct visual odometry | [uzh-rpg/rpg_svo](https://github.com/uzh-rpg/rpg_svo) |
| DSO | Monocular | Direct sparse odometry | [JakobEngel/dso](https://github.com/JakobEngel/dso) |
| LSD-SLAM | Monocular | Large-scale direct SLAM | [tum-vision/lsd_slam](https://github.com/tum-vision/lsd_slam) |

#### LiDAR SLAM

- [LIO-SAM](https://github.com/TixiaoShan/LIO-SAM) - LiDAR-inertial odometry
- [FAST-LIO](https://github.com/hku-mars/FAST_LIO) - Fast LiDAR-inertial odometry
- [FAST-LIO2](https://github.com/hku-mars/FAST_LIO) - Improved version with ikd-Tree
- [Cartographer](https://github.com/cartographer-project/cartographer) - Google's 2D/3D SLAM
- [RTAB-Map](https://github.com/introlab/rtabmap) - RGB-D, stereo, and LiDAR SLAM
- [LeGO-LOAM](https://github.com/RobustFieldAutonomyLab/LeGO-LOAM) - Lightweight LOAM
- [LOAM](https://github.com/laboshinl/loam_velodyne) - Original LOAM implementation
- [HDL Graph SLAM](https://github.com/koide3/hdl_graph_slam) - 3D graph-based SLAM

#### Localization Libraries

- [AMCL](https://github.com/ros-planning/navigation) - Adaptive Monte Carlo Localization
- [GTSAM](https://github.com/borglab/gtsam) - Factor graph optimization library
- [g2o](https://github.com/RainerKuemmerle/g2o) - General graph optimization framework
- [Ceres Solver](https://github.com/ceres-solver/ceres-solver) - Non-linear least squares solver
- [iSAM2](https://github.com/borglab/gtsam) - Incremental smoothing and mapping
- [MCL](https://github.com/ROBOTIS-GIT/turtlebot3) - Monte Carlo Localization

### Autonomous Navigation

Navigation systems enable robots to move safely from point A to point B.

#### Navigation Stacks

**ROS Navigation**
- [Nav2](https://github.com/ros-planning/navigation2) - ROS 2 navigation stack
  - Behavior trees for mission execution
  - Multiple planners and controllers
  - Lifecycle management
- [Navigation](https://github.com/ros-planning/navigation) - ROS 1 navigation
  - move_base for navigation control
  - Global and local planners

#### Path Planners

**Global Planners**
- Dijkstra - Optimal path finding
- A* - Heuristic search algorithm
- Theta* - Any-angle path planning
- [SBPL](https://github.com/sbpl/sbpl) - Search-based planning library
- [Hybrid A*](https://github.com/karlkurzer/path_planner) - For car-like vehicles

**Local Planners**
- [DWA (Dynamic Window Approach)](https://github.com/ros-planning/navigation) - Velocity space planning
- [TEB (Timed Elastic Band)](https://github.com/rst-tu-dortmund/teb_local_planner) - Optimal trajectory planning
- [MPC (Model Predictive Control)](https://github.com/rst-tu-dortmund/mpc_local_planner) - Optimization-based
- [Regulated Pure Pursuit](https://github.com/ros-planning/navigation2) - Path tracking controller

#### Autonomous Driving Stacks

| Stack | Organization | Features | GitHub |
|-------|--------------|----------|--------|
| Autoware | Autoware Foundation | Full AD stack, modular | [autowarefoundation/autoware](https://github.com/autowarefoundation/autoware) |
| Apollo | Baidu | Production-grade AD platform | [ApolloAuto/apollo](https://github.com/ApolloAuto/apollo) |
| OpenPilot | Comma.ai | Open-source driver assistance | [commaai/openpilot](https://github.com/commaai/openpilot) |
| CARMA | FHWA | Cooperative automation | [usdot-fhwa-stol/carma-platform](https://github.com/usdot-fhwa-stol/carma-platform) |

#### Obstacle Avoidance

- [Octomap](https://github.com/OctoMap/octomap) - 3D occupancy grid mapping
- [Voxblox](https://github.com/ethz-asl/voxblox) - Volumetric mapping
- [Elevation Mapping](https://github.com/anybotics/elevation_mapping) - 2.5D terrain representation
- [GridMap](https://github.com/ANYbotics/grid_map) - Universal grid map library

### Path & Motion Planning

Motion planning generates collision-free trajectories for robots.

#### Planning Libraries

**OMPL (Open Motion Planning Library)**
- [OMPL](https://github.com/ompl/ompl) - Sampling-based planning algorithms
  - **RRT (Rapidly-exploring Random Tree)** - Fast exploration
  - **RRT*** - Asymptotically optimal RRT
  - **PRM (Probabilistic Roadmap)** - Multi-query planning
  - **PRM*** - Optimal version of PRM
  - **BIT*** - Batch Informed Trees
  - **FMT*** - Fast Marching Tree
  - **KPIECE** - Kinodynamic planning
  - **EST** - Expansive Space Trees

**MoveIt**
- [MoveIt 2](https://github.com/ros-planning/moveit2) - ROS 2 manipulation framework
  - Motion planning with OMPL
  - Collision checking
  - Kinematics solvers
  - Pick and place
  - [MoveIt Task Constructor](https://github.com/ros-planning/moveit_task_constructor) - Complex task planning

#### Trajectory Optimization

| Library | Method | Features | GitHub |
|---------|--------|----------|--------|
| TOPP-RA | Time-optimal path parameterization | Velocity/acceleration limits | [hungpham2511/toppra](https://github.com/hungpham2511/toppra) |
| Ruckig | Jerk-limited trajectory generation | Real-time capable | [pantor/ruckig](https://github.com/pantor/ruckig) |
| CasADi | Numerical optimization | Optimal control problems | [casadi/casadi](https://github.com/casadi/casadi) |
| CHOMP | Covariant gradient optimization | Smooth collision-free paths | Built into MoveIt |
| STOMP | Stochastic trajectory optimization | Handles constraints well | Built into MoveIt |
| TrajOpt | Sequential convex optimization | Fast convergence | [joschu/trajopt](https://github.com/joschu/trajopt) |

#### Kinematic Libraries

- [KDL (Kinematics and Dynamics Library)](https://github.com/orocos/orocos_kinematics_dynamics) - Forward/inverse kinematics
- [IKFast](https://github.com/rdiankov/openrave) - Analytical IK solver generation
- [TRAC-IK](https://github.com/traclabs/trac_ik) - Improved IK solver
- [Pinocchio](https://github.com/stack-of-tasks/pinocchio) - Rigid body dynamics

### Robot Manipulation & Grasping

Manipulation systems enable robots to interact with objects.

#### Grasp Planning

| System | Approach | Features | GitHub |
|--------|----------|----------|--------|
| GraspIt! | Simulation-based | Quality metrics, stability | [graspit-simulator/graspit](https://github.com/graspit-simulator/graspit) |
| GPD | Geometric | Point cloud input | [atenpas/gpd](https://github.com/atenpas/gpd) |
| Dex-Net | Data-driven | Deep learning grasps | [BerkeleyAutomation/dex-net](https://github.com/BerkeleyAutomation/dex-net) |
| Contact-GraspNet | Learning-based | Contact-based grasping | [NVlabs/contact_graspnet](https://github.com/NVlabs/contact_graspnet) |
| 6-DOF GraspNet | Deep learning | Full 6-DOF grasps | [NVlabs/6dof-graspnet](https://github.com/NVlabs/6dof-graspnet) |
| VGN | Volumetric | 3D CNN for grasping | [ethz-asl/vgn](https://github.com/ethz-asl/vgn) |

#### Manipulation Frameworks

- [PyRobot](https://github.com/facebookresearch/pyrobot) - Python robotics framework
- [RoboSuite](https://github.com/ARISE-Initiative/robosuite) - Simulation for manipulation
- [OMPL.app](https://github.com/ompl/ompl) - Motion planning for manipulation
- [Drake](https://github.com/RobotLocomotion/drake) - Model-based design and verification
- [Manipulation Station](https://github.com/RobotLocomotion/drake) - Drake manipulation examples

#### Object Pose Estimation

- [PoseCNN](https://github.com/yuxng/PoseCNN) - CNN for 6D pose estimation
- [DenseFusion](https://github.com/j96w/DenseFusion) - RGB-D fusion for 6D pose
- [PVNet](https://github.com/zju3dv/pvnet) - Pixel-wise voting network
- [CosyPose](https://github.com/ylabbe/cosypose) - Multi-view object pose estimation
- [MegaPose](https://github.com/megapose6d/megapose6d) - Large-scale 6D pose estimation

### Behavior Trees & State Machines

Behavior trees provide hierarchical task execution for robots.

#### Behavior Tree Libraries

| Library | Language | Features | GitHub |
|---------|----------|----------|--------|
| BehaviorTree.CPP | C++ | Industry-standard, visual editor | [BehaviorTree/BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP) |
| py_trees | Python | ROS integration, visualization | [splintered-reality/py_trees](https://github.com/splintered-reality/py_trees) |
| py_trees_ros | Python | ROS 2 support | [splintered-reality/py_trees_ros](https://github.com/splintered-reality/py_trees_ros) |
| Behavior3 | JavaScript/C++ | Multi-language support | [behavior3/behavior3js](https://github.com/behavior3/behavior3js) |

#### State Machine Libraries

- [SMACH](https://github.com/ros/executive_smach) - State machine library for ROS
- [FlexBE](https://github.com/FlexBE/flexbe_behavior_engine) - Flexible behavior engine
- [SMACC](https://github.com/reelrbtx/SMACC) - State machine library for ROS 2
- [yasmin](https://github.com/uleroboticsgroup/yasmin) - Yet Another State Machine for ROS 2

#### Visual Editors

- [Groot](https://github.com/BehaviorTree/Groot) - Behavior tree IDE
- [FlexBE App](https://github.com/FlexBE/flexbe_app) - Web-based editor

### Robot Learning & Control

Machine learning and control systems for robotic applications.

#### Reinforcement Learning Frameworks

| Framework | Features | GitHub |
|-----------|----------|--------|
| Stable-Baselines3 | PyTorch RL algorithms | [DLR-RM/stable-baselines3](https://github.com/DLR-RM/stable-baselines3) |
| RLlib | Scalable RL, Ray integration | [ray-project/ray](https://github.com/ray-project/ray) |
| CleanRL | Single-file implementations | [vwxyzjn/cleanrl](https://github.com/vwxyzjn/cleanrl) |
| Tianshou | PyTorch, modular design | [thu-ml/tianshou](https://github.com/thu-ml/tianshou) |
| Acme | DeepMind's RL framework | [deepmind/acme](https://github.com/deepmind/acme) |
| RL-Games | GPU-accelerated training | [Denys88/rl_games](https://github.com/Denys88/rl_games) |

#### Imitation Learning

- [robomimic](https://github.com/ARISE-Initiative/robomimic) - Framework for robot learning from demonstrations
- [Diffusion Policy](https://github.com/columbia-ai-robotics/diffusion_policy) - Diffusion models for robot learning
- [Behavior Cloning](https://github.com/google-research/tensor2robot) - Learning from expert demonstrations
- [IBC (Implicit Behavior Cloning)](https://github.com/google-research/ibc) - Energy-based imitation learning

#### Robot Control Libraries

- [ros2_control](https://github.com/ros-controls/ros2_control) - Real-time control framework for ROS 2
- [Pinocchio](https://github.com/stack-of-tasks/pinocchio) - Rigid body dynamics
- [Crocoddyl](https://github.com/loco-3d/crocoddyl) - Optimal control library
- [mujoco-py](https://github.com/openai/mujoco-py) - Python bindings for MuJoCo
- [PyBullet](https://github.com/bulletphysics/bullet3) - Physics simulation
- [dm_control](https://github.com/deepmind/dm_control) - DeepMind control suite

#### Sim-to-Real Transfer

- [Domain Randomization](https://arxiv.org/abs/1703.06907) - Randomize simulation parameters
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim) - Photorealistic simulation
- [ROS-X-Habitat](https://github.com/ericchen321/ros_x_habitat) - Bridge between simulation and ROS

### Drone & UAV Systems

Software and systems for unmanned aerial vehicles.

#### Flight Controllers

| System | Type | Features | GitHub |
|--------|------|----------|--------|
| PX4 | Open-source | Modular, multi-vehicle | [PX4/PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) |
| ArduPilot | Open-source | Multi-vehicle, extensive features | [ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot) |
| Betaflight | Racing/FPV | High-performance firmware | [betaflight/betaflight](https://github.com/betaflight/betaflight) |
| iNav | Navigation | Fixed-wing focus | [iNavFlight/inav](https://github.com/iNavFlight/inav) |
| Paparazzi UAV | Research | Flexible architecture | [paparazzi/paparazzi](https://github.com/paparazzi/paparazzi) |

#### Ground Control Stations

- [QGroundControl](https://github.com/mavlink/qgroundcontrol) - Multi-platform GCS
- [Mission Planner](https://github.com/ArduPilot/MissionPlanner) - Full-featured Windows GCS
- [MAVProxy](https://github.com/ArduPilot/MAVProxy) - Command-line GCS
- [FlytConsole](https://github.com/flytbase/flytconsole) - Web-based GCS

#### MAVLink & Communication

- [MAVLink](https://github.com/mavlink/mavlink) - Lightweight messaging protocol
- [MAVSDK](https://github.com/mavlink/MAVSDK) - API for MAVLink systems
- [pymavlink](https://github.com/ArduPilot/pymavlink) - Python MAVLink library
- [ROS-MAVLink](https://github.com/mavlink/mavros) - MAVLink to ROS bridge

#### Drone Simulation

- [AirSim](https://github.com/microsoft/AirSim) - Simulator for drones and cars
- [RotorS](https://github.com/ethz-asl/rotors_simulator) - MAV gazebo simulator
- [PX4-SITL](https://github.com/PX4/PX4-Autopilot) - Software-in-the-loop simulation
- [FlightGoggles](https://github.com/mit-fast/FlightGoggles) - Photorealistic rendering

### Multi-Robot & Swarm Systems

Coordination and control of multiple robots.

#### Fleet Management

| System | Features | GitHub |
|--------|----------|--------|
| Open-RMF | Robot-agnostic fleet management | [open-rmf/rmf](https://github.com/open-rmf/rmf) |
| RobotFleet | Multi-robot coordination | [fleet-adapter/robotfleet](https://github.com/osrf/free_fleet) |
| Free Fleet | Interoperability layer | [osrf/free_fleet](https://github.com/osrf/free_fleet) |

#### Swarm Robotics

- [ARGoS](https://github.com/ilpincy/argos3) - Multi-physics simulation engine for swarms
- [Buzz](https://github.com/MISTLab/Buzz) - Programming language for swarms
- [ROS Swarm](https://github.com/ros-swarm) - ROS packages for swarm robotics
- [Crazyswarm](https://github.com/USC-ACTLab/crazyswarm) - Large swarms of Crazyflie drones

#### Multi-Robot SLAM

- [GTSAM](https://github.com/borglab/gtsam) - Multi-robot factor graph optimization
- [DOOR-SLAM](https://github.com/MISTLab/DOOR-SLAM) - Distributed multi-robot SLAM
- [Kimera-Multi](https://github.com/MIT-SPARK/Kimera-Multi) - Multi-robot metric-semantic SLAM
- [Swarm-SLAM](https://github.com/MISTLab/Swarm-SLAM) - Collaborative SLAM

#### Task Allocation

- [MRTA (Multi-Robot Task Allocation)](https://github.com/aau-cns/mrs_multirobot_planning) - Task assignment algorithms
- Auction-based methods
- Distributed consensus algorithms
- Market-based approaches

## Supporting Technologies

### Perception Datasets

High-quality datasets for training and evaluating perception systems.

#### Autonomous Driving Datasets

| Dataset | Sensors | Annotations | Scale | Link |
|---------|---------|-------------|-------|------|
| Waymo Open | LiDAR, Camera | 3D boxes, tracking | 1,950 scenes | [waymo.com/open](https://waymo.com/open/) |
| nuScenes | LiDAR, Radar, Camera | 3D boxes, tracking | 1,000 scenes | [nuscenes.org](https://www.nuscenes.org/) |
| KITTI | LiDAR, Camera, GPS/IMU | 3D boxes, depth, flow | 15K+ frames | [cvlibs.net/datasets/kitti](http://www.cvlibs.net/datasets/kitti/) |
| Argoverse 2 | LiDAR, Camera | 3D tracking, forecasting | 1,000 scenes | [argoverse.org](https://www.argoverse.org/) |
| Lyft Level 5 | LiDAR, Camera | 3D boxes | 55K scenes | [level-5.global](https://level-5.global/data/) |
| A2D2 | LiDAR, Camera | 3D boxes, semantic | 41K frames | [audi.com](https://www.a2d2.audi/) |
| PandaSet | LiDAR, Camera | 3D boxes, segmentation | 48K frames | [pandaset.org](https://pandaset.org/) |
| Cityscapes | Camera | Semantic, instance | 25K frames | [cityscapes-dataset.com](https://www.cityscapes-dataset.com/) |

#### Robotics Datasets

**Indoor/Outdoor Navigation**
- [TUM RGB-D](https://vision.in.tum.de/data/datasets/rgbd-dataset) - RGB-D SLAM benchmark
- [EuRoC MAV](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) - Micro aerial vehicle dataset
- [4Seasons](https://www.4seasons-dataset.com/) - Long-term autonomy dataset

**Manipulation & Grasping**
- [YCB Dataset](http://www.ycbbenchmarks.com/) - Object models and grasping data
- [ShapeNet](https://shapenet.org/) - 3D shape repository
- [RoboNet](https://www.robonet.wiki/) - Multi-robot manipulation dataset
- [Something-Something](https://20bn.com/datasets/something-something) - Human-object interaction

#### Event Camera Datasets

- [Event Camera Dataset](https://rpg.ifi.uzh.ch/davis_data.html) - DVS/DAVIS datasets
- [MVSEC](https://daniilidis-group.github.io/mvsec/) - Multi-vehicle stereo event camera
- [DSEC](https://dsec.ifi.uzh.ch/) - Driving stereo event camera
- [EventScape](https://rpg.ifi.uzh.ch/RAMNet.html) - Synthetic event camera data

#### Thermal & Multi-Modal

- [FLIR ADAS](https://www.flir.com/oem/adas/adas-dataset-form/) - Thermal images for ADAS
- [KAIST Multi-Spectral](https://soonminhwang.github.io/rgbt-ped-detection/) - RGB-thermal pedestrian
- [M3ED](https://github.com/daniilidis-group/m3ed) - Multi-modal event dataset

### Edge AI & Embedded Vision

Hardware and software for edge AI deployment.

#### Hardware Platforms

| Platform | Vendor | Compute | Features | Use Cases |
|----------|--------|---------|----------|-----------|
| Jetson Orin | NVIDIA | 275 TOPS | Ampere GPU, 32GB RAM | Robotics, autonomous vehicles |
| Jetson Xavier | NVIDIA | 32 TOPS | Volta GPU | Drones, edge servers |
| Jetson Nano | NVIDIA | 472 GFLOPS | Entry-level | Education, prototyping |
| Coral Dev Board | Google | 4 TOPS | Edge TPU | IoT, embedded vision |
| Coral USB Accelerator | Google | 4 TOPS | USB form factor | Adding AI to existing systems |
| Hailo-8 | Hailo | 26 TOPS | AI processor | Edge devices |
| Intel NCS 2 | Intel | - | Movidius VPU | Plug-and-play inference |
| Rockchip RK3588 | Rockchip | 6 TOPS | NPU integrated | SBCs, embedded systems |

#### Inference Frameworks

**Model Optimization**
- [TensorRT](https://github.com/NVIDIA/TensorRT) - NVIDIA's inference optimizer
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) - Cross-platform inference
- [OpenVINO](https://github.com/openvinotoolkit/openvino) - Intel optimization toolkit
- [TFLite](https://www.tensorflow.org/lite) - TensorFlow for mobile/edge
- [TVM](https://github.com/apache/tvm) - Compiler for ML models
- [ncnn](https://github.com/Tencent/ncnn) - Mobile neural network framework

**Quantization Tools**
- [PyTorch Quantization](https://pytorch.org/docs/stable/quantization.html) - Built-in quantization
- [TensorFlow Model Optimization](https://www.tensorflow.org/model_optimization) - Pruning and quantization
- [Neural Compressor](https://github.com/intel/neural-compressor) - Model compression

#### Edge AI Software

- [DeepStream SDK](https://developer.nvidia.com/deepstream-sdk) - NVIDIA streaming analytics
- [GStreamer](https://github.com/GStreamer/gstreamer) - Multimedia framework
- [VisionWorks](https://developer.nvidia.com/visionworks) - Computer vision primitives
- [EdgeTPU Compiler](https://coral.ai/docs/edgetpu/compiler/) - Compile for Edge TPU

### Sensor Fusion & Multi-Modal Perception

Combining multiple sensor modalities for robust perception.

#### Fusion Frameworks

| Framework | Modalities | Features | GitHub |
|-----------|------------|----------|--------|
| PyTorch3D | RGB, Depth, Point Cloud | Differentiable 3D ops | [facebookresearch/pytorch3d](https://github.com/facebookresearch/pytorch3d) |
| Kaolin | 3D, Point Cloud, Mesh | 3D deep learning | [NVIDIAGameWorks/kaolin](https://github.com/NVIDIAGameWorks/kaolin) |
| MMDetection3D | LiDAR, Camera, Radar | 3D object detection | [open-mmlab/mmdetection3d](https://github.com/open-mmlab/mmdetection3d) |
| OpenPCDet | LiDAR, Camera | 3D detection toolkit | [open-mmlab/OpenPCDet](https://github.com/open-mmlab/OpenPCDet) |
| Det3D | Multi-modal | Unified detection framework | [poodarchu/Det3D](https://github.com/poodarchu/Det3D) |

#### Camera-LiDAR Fusion

**Early Fusion** - Combine raw sensor data
- Point cloud colorization
- Frustum-based methods
- Voxel-based fusion

**Late Fusion** - Combine detection results
- Weighted averaging
- Bayesian fusion
- NMS-based combination

**Deep Fusion** - Learn fusion in neural networks
- [PointPainting](https://github.com/AmrElsersy/PointPainting) - Semantic segmentation + LiDAR
- [MVX-Net](https://github.com/open-mmlab/mmdetection3d) - Multi-view cross-modality
- [BEVFusion](https://github.com/mit-han-lab/bevfusion) - Unified BEV representation

#### Multi-Modal Libraries

- [Nuscenes-devkit](https://github.com/nutonomy/nuscenes-devkit) - Tools for nuScenes dataset
- [Waymo Open Dataset](https://github.com/waymo-research/waymo-open-dataset) - Waymo dataset tools
- [SECOND](https://github.com/traveller59/second.pytorch) - Sparsely embedded 3D detection
- [PointPillars](https://github.com/nutonomy/second.pytorch) - Fast 3D object detection

#### Calibration Tools

- [kalibr](https://github.com/ethz-asl/kalibr) - Multi-camera/IMU calibration
- [lidar_camera_calibration](https://github.com/ankitdhall/lidar_camera_calibration) - LiDAR-camera calibration
- [Apollo Camera-LiDAR Calibration](https://github.com/ApolloAuto/apollo) - Automated calibration
- [OpenCalib](https://github.com/PJLab-ADG/SensorsCalibration) - Multi-sensor calibration

### Research Papers & Publications

Key papers and venues for machine sensing research.

#### Breakthrough Papers

**SLAM & Localization**
- [ORB-SLAM](https://github.com/raulmur/ORB_SLAM2) - Mur-Artal et al., 2015
- [LSD-SLAM](https://github.com/tum-vision/lsd_slam) - Engel et al., 2014
- [ElasticFusion](https://github.com/mp3guy/ElasticFusion) - Whelan et al., 2015
- [Kimera](https://github.com/MIT-SPARK/Kimera) - Rosinol et al., 2020

**3D Object Detection**
- PointNet/PointNet++ - Qi et al., 2017
- VoxelNet - Zhou & Tuzel, 2018
- PointPillars - Lang et al., 2019
- SECOND - Yan et al., 2018

**Sensor Fusion**
- MV3D - Multi-View 3D Networks, Chen et al., 2017
- PointPainting - Vora et al., 2020
- BEVFusion - Liu et al., 2022

**Event Cameras**
- DVS - Lichtsteiner et al., 2008
- DAVIS - Brandli et al., 2014
- E2VID - Rebecq et al., 2019

#### Top Conferences

**Robotics**
- ICRA - International Conference on Robotics and Automation
- IROS - Intelligent Robots and Systems
- RSS - Robotics: Science and Systems
- CoRL - Conference on Robot Learning

**Computer Vision**
- CVPR - Computer Vision and Pattern Recognition
- ICCV - International Conference on Computer Vision
- ECCV - European Conference on Computer Vision
- 3DV - International Conference on 3D Vision

**AI & Machine Learning**
- NeurIPS - Neural Information Processing Systems
- ICML - International Conference on Machine Learning
- ICLR - International Conference on Learning Representations

#### Journals

- IEEE Transactions on Robotics (T-RO)
- International Journal of Robotics Research (IJRR)
- IEEE Robotics and Automation Letters (RA-L)
- Autonomous Robots
- Journal of Field Robotics
- IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)
- IEEE Transactions on Intelligent Transportation Systems (T-ITS)

#### Survey Papers

- [Vision-Based SLAM Survey](https://arxiv.org/abs/2108.06058) - Comprehensive SLAM review
- [3D Object Detection Survey](https://arxiv.org/abs/2004.03572) - 3D detection methods
- [Event Camera Survey](https://arxiv.org/abs/1904.08405) - Event-based vision
- [Sensor Fusion Survey](https://arxiv.org/abs/2008.09671) - Multi-modal perception

## Industry Trends 2025

### Key Technology Trends

**1. Foundation Models for Robotics**
- Large-scale pre-trained models for robot control
- Vision-language-action models (VLA)
- Few-shot learning for new tasks
- Examples: RT-2, PaLM-E, Gato

**2. Neural Radiance Fields (NeRF) in Robotics**
- 3D scene representation and reconstruction
- Novel view synthesis for simulation
- Digital twins of environments
- Real-time NeRF implementations

**3. 4D Occupancy Networks**
- Temporal 3D scene understanding
- Predict future occupancy states
- Better motion planning in dynamic environments
- Used in Tesla FSD, Waymo systems

**4. End-to-End Autonomous Driving**
- Direct sensor-to-control learning
- Reduced hand-crafted modules
- Large-scale data requirements
- Companies: Wayve, Tesla

**5. Solid-State LiDAR Mass Production**
- Lower cost, higher reliability
- Automotive-grade quality
- Smaller form factors
- Integration with ADAS systems

**6. Edge AI & Efficient Models**
- Transformer models on edge devices
- Quantization and pruning advances
- Specialized AI accelerators
- Sub-10W inference for complex models

**7. Multi-Modal Foundation Models**
- Combine vision, language, audio, sensors
- Better generalization across tasks
- Transfer learning from simulation to real world
- Examples: ImageBind, CLIP variants

**8. Neuromorphic Sensing Adoption**
- Event cameras in consumer drones
- Neuromorphic processors (Intel Loihi, BrainChip)
- Ultra-low latency applications
- Automotive safety systems

**9. 5G & Edge Computing for Robotics**
- Cloud-based robot intelligence
- Distributed computing for fleets
- Remote teleoperation with low latency
- Collaborative robots

**10. Sustainable & Green Robotics**
- Energy-efficient algorithms
- Solar-powered autonomous systems
- Recyclable robot components
- Carbon footprint reduction

### Emerging Applications

- **Agricultural Robotics** - Autonomous tractors, crop monitoring
- **Warehouse Automation** - AMRs, picking robots
- **Last-Mile Delivery** - Autonomous delivery robots
- **Healthcare Robotics** - Surgical robots, care assistants
- **Construction Automation** - Autonomous construction equipment
- **Underwater Robotics** - Ocean exploration, inspection
- **Space Robotics** - Planetary rovers, satellite servicing

### Market Growth

- Autonomous vehicle market: $75B by 2030
- Service robotics: $103B by 2030
- Industrial robotics: $87B by 2030
- Drone market: $58B by 2030

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

**Guidelines:**
- Add one link per Pull Request
- Add the link in alphabetical order within its category
- Check that the link works and points to the right resource
- Write a short description for the link
- Keep descriptions concise and factual
- Include GitHub stars/badges if available

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
