# Autonomous Vehicle Perception: Course Index

This is the home page of the course. Reopen it at the start of every session to see what is done and what comes next.

## Contents

- [How to use this index](#how-to-use-this-index)
- [Learning goal and team context](#learning-goal-and-team-context)
- [Prerequisites](#prerequisites)
- [Curriculum map](#curriculum-map)
- [Phase 1: Driving stack and sensors](#phase-1-driving-stack-and-sensors)
- [Phase 2: Maths of space, uncertainty and time](#phase-2-maths-of-space-uncertainty-and-time)
- [Phase 3: Images and camera geometry](#phase-3-images-and-camera-geometry)
- [Phase 4: Classical computer vision](#phase-4-classical-computer-vision)
- [Phase 5: Neural network fundamentals](#phase-5-neural-network-fundamentals)
- [Phase 6: Datasets](#phase-6-datasets)
- [Phase 7: 2D object detection](#phase-7-2d-object-detection)
- [Phase 8: ROS 2 for perception](#phase-8-ros-2-for-perception)
- [Phase 9: Multi-object tracking](#phase-9-multi-object-tracking)
- [Phase 10: 3D perception from point clouds](#phase-10-3d-perception-from-point-clouds)
- [Phase 11: Sensor fusion](#phase-11-sensor-fusion)
- [Phase 12: Embedded deployment](#phase-12-embedded-deployment)
- [Phase 13: Advanced topics](#phase-13-advanced-topics)
- [Phase 14: Capstone project](#phase-14-capstone-project)
- [Team interface (DRAFT)](#team-interface-draft)
- [Progress log](#progress-log)

## How to use this index

- Say **"next topic"** to get the first topic marked `Not started`, or name an ID such as `3.2`.
- Each lesson is saved as `perception-course/lessons/<ID>-<short-slug>.md`.
- A topic's status is either `Not started` or `Done`. It changes to `Done`, with a progress log entry, when its lesson has been generated.
- Topics are in study order: every prerequisite appears earlier in the list. If you jump ahead, check the Prereqs column first.
- All commands and code are for Linux. The environment and the rules for future sessions are in [CLAUDE.md](CLAUDE.md).
- Hours are estimates for a beginner and cover reading, running the code, the quiz and the mini project.

**Lesson rules, for future sessions**

1. Sections, in order: title, objectives and prerequisites; concept explanation (intuition, then maths); Mermaid diagrams (at least one flowchart or sequence diagram per major concept); complete runnable code with comments; setup and installation on Linux (exact commands, versions, and a check for each step); code walkthrough; points to remember; summary (one short paragraph); quiz (5 questions, answers in a collapsible `<details>` block); mini project linked to a specific later topic.
2. Use only free resources, each with its URL. Mark any resource or link that is not certain to exist as [uncertain].
3. Size each lesson for one sitting. Do not include fill-in templates, note tables or note-taking scaffolds.
4. Ask before deleting a file, adding a dependency, installing a package, downloading a dataset, or changing anything outside `perception-course/`.
5. After writing a file, reopen it and check that every code and Mermaid block is well-formed. Then report the changed paths and a two-sentence summary.

## Learning goal and team context

**Goal:** go from complete beginner to being able to design, build, evaluate and deploy a perception system that detects and tracks objects around a car, and explain why each part works.

**Team context:** our team is building an autonomous car. The perception team turns raw sensor data into a list of objects: what each one is, where it is, how big it is and how it is moving. The ROS team uses that list for planning and control, so a late, missing or wrong detection directly affects how the car drives.

```mermaid
flowchart LR
    S["Sensors: camera, LiDAR, radar, IMU, GPS"] --> P["Perception (our team)"]
    P --> D["Object detection and tracking"]
    D --> R["ROS 2 messages"]
    R --> L["Planning (ROS team)"]
    L --> C["Control (ROS team)"]
    C --> V["Steering, throttle, brake"]
```

## Prerequisites

Try each self-check before topic 1.1. You do not need to be an expert: topics 1.8, 2.1 and 2.5 revisit the parts used in this course.

| Skill | What you need | Self-check | If you struggle |
|---|---|---|---|
| Python | Functions, lists, dictionaries, loops, classes, reading files | Without help, write a function that takes a list of `(name, score)` pairs and returns the names scoring above 0.5, sorted by score. Aim for under 15 minutes. | Learn basic Python before 1.8. Topics 1.1 to 1.7 are fine to start now. |
| Basic linear algebra | Vectors, dot product, matrix multiplication | By hand, multiply the 2x2 matrix `[[0, -1], [1, 0]]` by the vector `[1, 0]`, then say what the matrix does geometrically. (You should get `[0, 1]`: a 90 degree anticlockwise rotation.) | Take extra time on 2.1 before going further. |
| Basic probability | Mean, variance, conditional probability | Explain in your own words why "80% of real pedestrians are detected" differs from "80% of pedestrian detections are real". | Take extra time on 2.5. You need this for 7.3 and all of Phase 9. |

## Curriculum map

```mermaid
flowchart TD
    P1["Phase 1: Stack and sensors"] --> P2["Phase 2: Maths of space and time"]
    P2 --> P3["Phase 3: Camera geometry"]
    P3 --> P4["Phase 4: Classical vision"]
    P4 --> P5["Phase 5: Neural networks"]
    P5 --> P6["Phase 6: Datasets"]
    P6 --> P7["Phase 7: 2D detection"]
    P7 --> P8["Phase 8: ROS 2"]
    P8 --> P9["Phase 9: Tracking"]
    P9 --> P10["Phase 10: 3D perception"]
    P10 --> P11["Phase 11: Sensor fusion"]
    P11 --> P12["Phase 12: Deployment"]
    P12 --> P13["Phase 13: Advanced topics"]
    P13 --> P14["Phase 14: Capstone"]
```

| Phase | Topics | Hours | What you can do afterwards |
|---|---|---|---|
| 1 | 8 | 17 | Explain the driving stack and choose sensors for a job |
| 2 | 6 | 16 | Move points between coordinate frames and reason about noise and delay |
| 3 | 7 | 21 | Calibrate a camera and project 3D points into an image |
| 4 | 4 | 12 | Build a lane finder without machine learning |
| 5 | 7 | 23 | Train and debug a neural network in PyTorch |
| 6 | 4 | 11 | Load driving datasets and prepare your own data |
| 7 | 10 | 28 | Train a 2D detector and measure it properly |
| 8 | 7 | 22 | Publish detections to the ROS team in a standard format |
| 9 | 7 | 22 | Give objects stable IDs and velocities |
| 10 | 9 | 30 | Detect and track objects in 3D from LiDAR |
| 11 | 7 | 23 | Combine sensors into one reliable object list |
| 12 | 7 | 22 | Run perception in real time on the car's computer |
| 13 | 8 | 26 | Follow current research and handle difficult conditions |
| 14 | 6 | 46 | Deliver a complete, tested perception system |
| **Total** | **97** | **319** | |

## Phase 1: Driving stack and sensors

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 1.1 | The autonomous driving stack | Describe how sensing, perception, localization, prediction, planning and control fit together | None | 2 | Done |
| 1.2 | What perception must deliver | Define perception's tasks, outputs and operating conditions, and what its errors cost downstream | 1.1 | 2 | Not started |
| 1.3 | Cameras | Explain how a camera captures a scene, and where it fails | 1.1 | 2 | Not started |
| 1.4 | LiDAR | Explain how laser ranging produces a point cloud, and where it fails | 1.1 | 2 | Not started |
| 1.5 | Radar and ultrasonic sensors | Explain how radar measures range and radial velocity, and where ultrasonics help | 1.1 | 2 | Not started |
| 1.6 | IMU, GPS/GNSS and wheel odometry | Explain how the car measures its own motion and position, and how each source drifts or drops out | 1.1 | 2 | Not started |
| 1.7 | Sensor trade-offs and sensor suites | Compare sensors by range, resolution, cost and weather, and justify a sensor layout | 1.2, 1.3, 1.4, 1.5, 1.6 | 2 | Not started |
| 1.8 | Python toolkit for perception | Set up an isolated Python environment and use NumPy and Matplotlib on sensor-like data | None | 3 | Not started |

## Phase 2: Maths of space, uncertainty and time

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 2.1 | Vectors and matrices for perception | Use vectors, dot products, matrix products and inverses with geometric intuition | 1.8 | 3 | Not started |
| 2.2 | Coordinate frames on a car | Name the main frames (sensor, vehicle, odometry, map) and their axis conventions | 1.7, 2.1 | 2 | Not started |
| 2.3 | Rotations in 2D and 3D | Convert between rotation matrices, Euler angles and quaternions, and avoid common traps | 2.1, 2.2 | 3 | Not started |
| 2.4 | Rigid transforms | Chain and invert 4x4 transforms to move points between any two frames | 2.3 | 3 | Not started |
| 2.5 | Probability and Gaussians for noisy sensors | Model measurement noise with means, variances, covariances and Bayes' rule | 1.8, 2.1 | 3 | Not started |
| 2.6 | Time, latency and synchronization | Quantify the position error caused by late or misaligned sensor data | 1.7, 2.4 | 2 | Not started |

## Phase 3: Images and camera geometry

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 3.1 | Image basics | Manipulate images as arrays: pixels, channels, colour spaces, resizing and cropping | 1.3, 1.8 | 2 | Not started |
| 3.2 | The pinhole camera model | Derive how a 3D point becomes a 2D image point using similar triangles | 1.3, 2.1 | 3 | Not started |
| 3.3 | Intrinsics and lens distortion | Build the camera matrix K and correct radial and tangential distortion | 3.1, 3.2 | 3 | Not started |
| 3.4 | Extrinsics and full projection | Project points from the vehicle frame to pixels using rotation, translation and K | 2.4, 3.3 | 3 | Not started |
| 3.5 | Camera calibration | Estimate intrinsics and distortion from checkerboard images and judge reprojection error | 3.4 | 4 | Not started |
| 3.6 | Homographies and bird's-eye view | Warp the road plane to a top-down view and know when the flat-ground assumption breaks | 3.4 | 3 | Not started |
| 3.7 | Stereo vision and depth | Compute depth from disparity and predict how its error grows with distance | 3.5 | 3 | Not started |

## Phase 4: Classical computer vision

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 4.1 | Filtering, convolution and gradients | Blur, sharpen and find intensity changes with kernels, the basis of CNNs | 2.1, 3.1 | 3 | Not started |
| 4.2 | Edges, thresholds and contours | Extract shapes using Canny, colour thresholds, contours and the Hough transform | 4.1 | 3 | Not started |
| 4.3 | Classical lane detection | Build a lane finder from edges, a bird's-eye view and curve fitting | 3.6, 4.2 | 3 | Not started |
| 4.4 | Features, matching and optical flow | Detect keypoints, match them across frames and estimate image motion | 4.1 | 3 | Not started |

## Phase 5: Neural network fundamentals

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 5.1 | Machine learning basics | Fit a model by minimising a loss with gradient descent, using separate train and test data | 2.1, 2.5 | 3 | Not started |
| 5.2 | Neurons, layers and backpropagation | Build and train a small network from scratch in NumPy | 5.1 | 4 | Not started |
| 5.3 | PyTorch and the training loop | Write a clean training and validation loop with tensors, autograd and data loaders | 5.2 | 3 | Not started |
| 5.4 | Convolutional neural networks | Explain convolution, pooling and receptive field, and train an image classifier | 4.1, 5.3 | 4 | Not started |
| 5.5 | Training networks well | Diagnose overfitting and fix it with augmentation, regularization and learning-rate choices | 5.4 | 3 | Not started |
| 5.6 | Backbones and transfer learning | Reuse a pretrained network such as ResNet on a small dataset | 5.5 | 3 | Not started |
| 5.7 | Attention and transformers | Explain self-attention and cross-attention, and how vision transformers use them | 5.4 | 3 | Not started |

## Phase 6: Datasets

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 6.1 | The driving dataset landscape | Compare KITTI, nuScenes, Waymo Open, BDD100K and others by sensors, labels, size and licence | 1.7 | 2 | Not started |
| 6.2 | Working with KITTI | Parse KITTI images, point clouds, labels and calibration, and draw 3D boxes on an image | 3.4, 6.1 | 3 | Not started |
| 6.3 | Working with nuScenes | Navigate scenes, samples and annotations, and transform them between frames | 2.6, 6.2 | 3 | Not started |
| 6.4 | Building your own dataset | Plan recording, labelling, quality checks and leak-free splits for our car | 5.5, 6.1 | 3 | Not started |

## Phase 7: 2D object detection

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 7.1 | Bounding boxes and IoU | Represent boxes in common formats and measure overlap with intersection over union | 3.1, 5.4 | 2 | Not started |
| 7.2 | Confidence scores and non-maximum suppression | Turn many overlapping raw predictions into one box per object | 7.1 | 2 | Not started |
| 7.3 | Precision, recall and mAP | Compute detection metrics by hand and in code, and interpret them | 2.5, 7.2 | 3 | Not started |
| 7.4 | Two-stage detectors | Explain region proposals and the R-CNN family, and run Faster R-CNN | 5.6, 7.2 | 3 | Not started |
| 7.5 | One-stage detectors | Explain YOLO and SSD style detectors, anchors, anchor-free heads and focal loss | 7.4 | 3 | Not started |
| 7.6 | Transformer detectors | Explain how DETR predicts a set of objects without non-maximum suppression | 5.7, 7.5 | 3 | Not started |
| 7.7 | Fine-tuning a detector on driving data | Train, validate and compare a detector on cars, pedestrians and cyclists | 6.2, 6.4, 7.3, 7.5 | 4 | Not started |
| 7.8 | Segmentation and drivable area | Label every pixel as road, vehicle and so on, and measure mean IoU | 5.6, 7.1 | 3 | Not started |
| 7.9 | Error analysis for driving | Break errors down by distance, size, occlusion and class to find the dangerous ones | 7.7 | 2 | Not started |
| 7.10 | Traffic lights and signs | Detect small objects and classify their state reliably over several frames | 7.9 | 3 | Not started |

## Phase 8: ROS 2 for perception

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 8.1 | ROS 2 concepts and setup | Explain nodes, topics, messages, services and parameters, and run a first demo | 1.8 | 4 | Not started |
| 8.2 | Writing ROS 2 nodes in Python | Create a package with a publisher, a subscriber, parameters and a launch file | 8.1 | 4 | Not started |
| 8.3 | Frames in ROS 2 with tf2 | Publish and look up transforms using standard ROS frame names and axes | 2.4, 8.2 | 3 | Not started |
| 8.4 | Sensor messages, QoS and time sync | Subscribe to images and point clouds, choose QoS settings and align timestamps | 2.6, 8.2 | 3 | Not started |
| 8.5 | Recording and visualizing | Record and replay data with rosbag2 and inspect it in RViz | 8.3, 8.4 | 2 | Not started |
| 8.6 | Publishing detections | Wrap a detector in a node that publishes `vision_msgs` detections | 7.7, 8.5 | 4 | Not started |
| 8.7 | The perception interface contract | Finalize message types, frames, rates and failure behaviour with the ROS team | 8.6 | 2 | Not started |

## Phase 9: Multi-object tracking

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 9.1 | The tracking problem and motion models | Define state, prediction and update, with constant-velocity and turning models | 2.5, 7.1 | 2 | Not started |
| 9.2 | The Kalman filter | Derive and implement a Kalman filter that estimates position and velocity | 2.1, 9.1 | 4 | Not started |
| 9.3 | Extended and unscented Kalman filters | Handle turning motion and nonlinear sensors such as radar | 9.2 | 3 | Not started |
| 9.4 | Data association | Match detections to tracks with gating, cost matrices and the Hungarian algorithm | 7.1, 9.2 | 3 | Not started |
| 9.5 | Practical trackers | Build SORT, then explain what DeepSORT and ByteTrack add | 7.7, 9.4 | 4 | Not started |
| 9.6 | Track management and metrics | Control track creation and deletion, and evaluate with MOTA, IDF1 and HOTA | 7.3, 9.5 | 3 | Not started |
| 9.7 | A tracking node in ROS 2 | Consume detections and publish tracks with stable IDs | 8.6, 9.6 | 3 | Not started |

## Phase 10: 3D perception from point clouds

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 10.1 | Point cloud basics | Load, transform and visualize point clouds, and explain their sparsity | 1.4, 2.4 | 3 | Not started |
| 10.2 | Filtering and ground removal | Crop, voxel-downsample and remove the road with RANSAC | 10.1 | 3 | Not started |
| 10.3 | Clustering and box fitting | Find objects without learning, using Euclidean clustering and oriented boxes | 10.2 | 3 | Not started |
| 10.4 | Learning on raw points | Explain how PointNet handles unordered points, and train a small version | 5.4, 10.1 | 4 | Not started |
| 10.5 | Voxel, pillar and centre-based detectors | Explain VoxelNet, PointPillars and CenterPoint, and their speed and accuracy trade-offs | 7.5, 10.4 | 4 | Not started |
| 10.6 | 3D boxes and 3D metrics | Compute bird's-eye-view and 3D IoU, and interpret KITTI AP and the nuScenes detection score | 6.3, 7.3, 10.1 | 3 | Not started |
| 10.7 | Running a 3D detector | Run and evaluate a pretrained LiDAR detector on real driving data | 10.5, 10.6 | 4 | Not started |
| 10.8 | 3D from a single camera | Estimate depth and 3D boxes from one image and explain why it is hard | 3.4, 7.5, 10.6 | 3 | Not started |
| 10.9 | 3D multi-object tracking | Extend tracking to 3D boxes with position, heading and velocity | 9.6, 10.7 | 3 | Not started |

## Phase 11: Sensor fusion

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 11.1 | Why and where to fuse | Compare early, mid-level and late fusion, and choose one for given constraints | 1.7, 7.5, 10.5 | 2 | Not started |
| 11.2 | LiDAR-camera calibration and projection | Estimate and verify the LiDAR-to-camera transform, and overlay points on images | 3.5, 6.2, 10.1 | 4 | Not started |
| 11.3 | Late fusion of camera and LiDAR | Combine 2D detections with LiDAR clusters to get labelled 3D objects | 7.7, 9.4, 10.3, 11.1, 11.2 | 3 | Not started |
| 11.4 | Radar processing and fusion | Use radar range and Doppler velocity, and filter clutter and false returns | 1.5, 9.3, 11.1 | 3 | Not started |
| 11.5 | Ego-motion from IMU, GNSS and odometry | Estimate the car's own motion and use it to compensate sensor data | 1.6, 2.6, 9.3 | 3 | Not started |
| 11.6 | Multi-sensor tracking | Fuse asynchronous camera, LiDAR and radar measurements into one track list | 10.9, 11.3, 11.4, 11.5 | 4 | Not started |
| 11.7 | Deep fusion in bird's-eye view | Explain how BEVFusion-style networks merge camera and LiDAR features | 5.7, 10.5, 11.1 | 4 | Not started |

## Phase 12: Embedded deployment

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 12.1 | Embedded hardware and compute budgets | Compare onboard computers such as NVIDIA Jetson by compute, memory, power and heat | 5.4 | 2 | Not started |
| 12.2 | Profiling the perception pipeline | Measure end-to-end latency and find the true bottleneck | 8.6, 12.1 | 3 | Not started |
| 12.3 | Model export and acceleration | Export a detector to ONNX, run it with TensorRT and confirm the outputs match | 7.7, 12.2 | 4 | Not started |
| 12.4 | Quantization and model compression | Trade accuracy for speed with FP16, INT8, pruning and distillation | 12.3 | 3 | Not started |
| 12.5 | C++ for perception nodes | Read and write a simple C++ ROS 2 node, and know when C++ is worth it | 8.6 | 4 | Not started |
| 12.6 | Reproducible deployment with containers | Package the perception stack so it runs the same on a laptop and on the car | 8.6, 12.3 | 3 | Not started |
| 12.7 | Health monitoring and degraded modes | Detect sensor or model failure and tell the ROS team clearly | 8.7, 12.2 | 3 | Not started |

## Phase 13: Advanced topics

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 13.1 | Multi-camera bird's-eye-view perception | Explain how Lift-Splat-Shoot and BEVFormer turn several cameras into one top-down view | 5.7, 10.8, 11.7 | 4 | Not started |
| 13.2 | Occupancy prediction | Represent free and occupied space so that unknown objects are not missed | 13.1 | 3 | Not started |
| 13.3 | Uncertainty and unfamiliar objects | Calibrate confidence scores and flag inputs unlike the training data | 2.5, 7.9 | 3 | Not started |
| 13.4 | Adverse weather and domain shift | Measure and reduce performance loss at night, in rain and in new places | 7.9, 11.1 | 3 | Not started |
| 13.5 | Simulation testing | Test perception against ground truth in a simulator such as CARLA | 6.4, 8.6 | 4 | Not started |
| 13.6 | Safety for perception | Explain the ideas behind ISO 26262 and SOTIF (ISO 21448), and write testable perception requirements | 7.9, 12.7 | 3 | Not started |
| 13.7 | The data engine | Choose which new data to label using active learning and failure mining | 6.4, 7.9 | 3 | Not started |
| 13.8 | Research frontiers and reading papers | Read a perception paper critically, covering end-to-end driving and foundation models | 11.7, 13.1 | 3 | Not started |

## Phase 14: Capstone project

Build one perception system that takes recorded or live sensor data and gives the ROS team a tracked 3D object list in real time. These milestones take longer than normal topics: each lesson is a one-sitting project brief, and the hours include the build work spread over several sessions.

| ID | Title | Goal | Prereqs | Hours | Status |
|---|---|---|---|---|---|
| 14.1 | Requirements and system design | Write measurable targets and an architecture agreed with the ROS team | 8.7, 11.1, 12.1 | 4 | Not started |
| 14.2 | Data and baseline | Assemble the evaluation data and measure a simple end-to-end baseline | 6.4, 10.7, 14.1 | 8 | Not started |
| 14.3 | Detection, fusion and tracking pipeline | Build the full offline pipeline and beat the baseline | 11.6, 14.2 | 12 | Not started |
| 14.4 | ROS 2 integration | Run the pipeline as ROS 2 nodes that meet the agreed interface | 9.7, 14.3 | 8 | Not started |
| 14.5 | Embedded optimization | Meet the latency and rate targets on the target computer | 12.4, 12.6, 14.4 | 8 | Not started |
| 14.6 | Evaluation and handover | Test failure cases, then demonstrate and document the system for the ROS team | 12.7, 14.5 | 6 | Not started |

## Team interface (DRAFT)

> **Status: draft, to be refined.** These are proposed starting values, not decisions agreed with the ROS team. Review them in topic 8.6 and finalize them in 8.7.

```mermaid
flowchart LR
    CAM["Camera driver"] --> DET2["2D detector"]
    LID["LiDAR driver"] --> DET3["3D detector"]
    RAD["Radar driver (if fitted)"] --> TRK
    DET2 --> TRK["Fusion and tracking"]
    DET3 --> TRK
    DET2 -->|"/perception/detections_2d"| ROS["ROS team: planning and control"]
    DET3 -->|"/perception/detections_3d"| ROS
    TRK -->|"/perception/tracks"| ROS
    MON["Health monitor"] -->|"/diagnostics"| ROS
```

### Published topics

| Topic | Message type | Contents | Frame ID | Proposed rate |
|---|---|---|---|---|
| `/perception/detections_2d` | `vision_msgs/msg/Detection2DArray` | Image-plane boxes, mainly for debugging and traffic lights | `camera_front_optical_frame` | Camera rate, 15 to 30 Hz |
| `/perception/detections_3d` | `vision_msgs/msg/Detection3DArray` | 3D boxes for a single frame, no history | `base_link` | LiDAR rate, about 10 Hz |
| `/perception/tracks` | To be decided (see open questions) | 3D boxes with stable IDs and velocities; the main input for planning | `odom` | At least 10 Hz |
| `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | Health of sensors and perception nodes | Not applicable | 1 Hz |

### Fields in each 3D detection

| Field | Meaning | Unit |
|---|---|---|
| `header.stamp` | Time the sensor captured the data, not the time of publishing | ROS time |
| `header.frame_id` | Frame in which all positions are expressed | Text |
| `detections[].results[].hypothesis.class_id` | Object class, from the agreed class list | Text |
| `detections[].results[].hypothesis.score` | Confidence | 0 to 1 |
| `detections[].results[].pose` | Object pose with 6x6 covariance | Metres, radians (covariance) |
| `detections[].bbox.center` | Box centre position, and orientation as a quaternion | Metres |
| `detections[].bbox.size` | Box length (x), width (y) and height (z) | Metres |
| `detections[].id` | Track ID if known, otherwise empty | Text |

2D detections use the same `results` structure, with a box given by `bbox.center.position.x`, `bbox.center.position.y`, `bbox.size_x` and `bbox.size_y` in pixels.

### Conventions

- **Vehicle frame `base_link`:** x forward, y left, z up (the ROS standard, REP 103).
- **Camera optical frames:** x right, y down, z forward.
- **Units:** metres, seconds and radians.
- **Initial class list:** `car`, `truck`, `bus`, `motorcycle`, `bicycle`, `pedestrian`, `traffic_cone`, `unknown`. An obstacle that cannot be classified is published as `unknown`, not dropped.
- **Nothing detected:** still publish an empty array, so silence always means a fault.
- **Latency target:** under 100 ms from sensor capture to publishing.
- **QoS:** reliable, keep the last 5 messages, for perception outputs.

### Open questions for the ROS team

1. Which ROS 2 distribution and operating system does the car use?
2. Which message type should carry tracks? `vision_msgs` detections have no velocity field, so the options are a small custom message or an existing one such as Autoware's tracked objects message.
3. Which sensors, mounting positions and onboard computer does the car have?
4. Should tracks be in `odom`, `map` or `base_link`, and who publishes those transforms?
5. Where is the `base_link` origin, for example the centre of the rear axle at ground level?
6. What range, rate, latency and minimum confidence does planning need?
7. Is velocity expected relative to the ground or relative to the car?
8. How should the car react if perception messages stop or arrive late?

## Progress log

| Date | Topic | Entry |
|---|---|---|
| 2026-12-20 | Setup | Created the course index. No lessons generated yet. Next topic: 1.1. |
| 2026-12-20 | 1.1 | Generated the lesson [The Autonomous Driving Stack](lessons/1.1-autonomous-driving-stack.md). Next topic: 1.2. |
| 2026-12-20 | Setup | Converted the course to Linux and added `CLAUDE.md`. The ROS 2 distro will be chosen after checking the Linux laptop. Next topic: 1.2. |
