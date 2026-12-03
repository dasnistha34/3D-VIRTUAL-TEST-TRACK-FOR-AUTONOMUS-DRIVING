# 3D Virtual Test Track for Autonomous Driving

Design a 3D virtual environment to test the diverse conditions needed to develop an autonomous vehicle.

> Submission for the [MathWorks Excellence in Innovation](https://github.com/mathworks/MathWorks-Excellence-in-Innovation) project: *3D Virtual Test Track for Autonomous Driving*.

**Author:** [Your Name] · **Institution:** [Your Institution / Department] · **Contact:** [email or GitHub handle]

---

## Table of Contents

1. [Overview](#overview)
2. [Motivation](#motivation)
3. [Features](#features)
4. [System Architecture](#system-architecture)
5. [Requirements](#requirements)
6. [Repository Structure](#repository-structure)
7. [Getting Started](#getting-started)
8. [Test Scenarios](#test-scenarios)
9. [Evaluation](#evaluation)
10. [Challenges and Limitations](#challenges-and-limitations)
11. [Future Work](#future-work)
12. [References](#references)
13. [License](#license)

---

## Overview

Testing an autonomous vehicle on real roads is slow, expensive and, for hazardous situations, unsafe. This project builds a 3D virtual test track where autonomous driving algorithms can be exercised under many repeatable conditions from a desktop.

The environment combines:

- a 3D scene of a test track (roads, lanes, intersections, signs, traffic signals),
- a virtual ego vehicle with simulated camera and lidar sensors,
- parameterised traffic scenarios, including edge cases,
- closed-loop co-simulation with MATLAB and Simulink.

## Motivation

- Safe testing of dangerous scenarios (sudden braking, pedestrian crossing, cut-ins).
- Repeatable tests with one parameter varied at a time.
- Lower cost and faster iteration than physical road testing.
- Early detection of software defects before real-vehicle trials.

## Features

- Realistic 3D track with urban-style elements
- Sensor models configured to match real hardware parameters
- Library of reusable, parameterised scenarios
- Closed-loop control: sensor data out, steering/throttle/brake commands back
- Result logging and visualisation in MATLAB

## System Architecture

| Layer | Role |
|---|---|
| Scene | 3D track rendered in the simulation engine |
| Vehicle and sensors | Ego vehicle dynamics plus camera and lidar models |
| Scenario | Other vehicles and pedestrians with defined trajectories and triggers |
| Algorithm | Perception, planning and control in MATLAB/Simulink |

Each simulation step, sensor data flows from the 3D scene to the algorithms, and control commands flow back to the vehicle.

```
 3D Scene (Unreal Engine)  ──sensor data──▶  MATLAB / Simulink
        ▲                                         │
        └──────────── control commands ◀──────────┘
```

## Requirements

- MATLAB and Simulink (version: [fill in])
- Automated Driving Toolbox
- RoadRunner (optional, for building the scene)
- Unreal Engine-based 3D simulation environment (version: [fill in])
- Additional toolboxes used: [fill in, e.g. Computer Vision Toolbox, Lidar Toolbox]

## Repository Structure

Adjust to match your actual files.

```
3D Virtual Test Track for Autonomous Driving/
├── README.md
├── LICENSE
├── scenes/          # RoadRunner / Unreal scene files
├── models/          # Simulink vehicle and sensor models
├── scenarios/       # Scenario definitions and scripts
├── algorithms/      # Perception, planning, control code
├── scripts/         # Setup and run scripts
├── results/         # Logs, plots, screenshots
└── docs/            # Project report and images
```

## Getting Started

1. Clone the repository:
   ```
   git clone https://github.com/<your-username>/MathWorks-Excellence-in-Innovation.git
   ```
2. Open MATLAB and set the project folder as the current folder.
3. Run the setup script: `[fill in, e.g. setup.m]`
4. Open the Simulink model: `[fill in, e.g. models/testTrack.slx]`
5. Choose a scenario and click **Run**.
6. View logged results with: `[fill in, e.g. scripts/plotResults.m]`

## Test Scenarios

| # | Scenario | Purpose |
|---|---|---|
| 1 | Lane following (straight and curved) | Baseline control |
| 2 | Traffic light / stop sign handling | Rule compliance |
| 3 | Lead vehicle sudden braking | Collision avoidance |
| 4 | Pedestrian crossing | Vulnerable road user safety |
| 5 | Vehicle cut-in | Gap and speed control |
| 6 | Junction and railway crossing | Complex urban driving |
| 7 | Changed lighting and weather | Perception robustness |

## Evaluation

Replace placeholders with your recorded results.

| Scenario | Success criterion | Metric | Result |
|---|---|---|---|
| Lane following | Stays in lane | Max lateral error (m) | [fill in] |
| Traffic light stop | Stops before line | Stopping distance error (m) | [fill in] |
| Sudden braking ahead | No collision | Minimum time-to-collision (s) | [fill in] |
| Pedestrian crossing | No collision | Minimum distance (m) | [fill in] |
| Cut-in | Safe gap kept | Minimum gap (m) | [fill in] |

Add screenshots or a demo video here: `![Demo](docs/demo.png)`

## Challenges and Limitations

- Gap between simulated and real sensor behaviour
- Time needed to build accurate 3D scenes
- Computational cost of high-fidelity rendering
- Scenario coverage depends on what the designer anticipates

## Future Work

- Import real maps and recorded drives to auto-generate scenes
- Add radar, GPS/IMU, and richer weather models
- Automated scenario variation to search for failures
- Cloud-scale batch testing and hardware-in-the-loop

## References

1. A. Jayaraman, A. Micks, E. Gross, "Creating 3D Virtual Driving Environments for Simulation-Aided Development of Autonomous Driving and Active Safety," SAE Technical Paper 2017-01-0107.
2. M. Roggero, S. Sharma, W. Tripp, M. Corless, S. K. Chaganti, "Creation and Variation of Traffic Scenarios for Virtual Validation of Automated Driving Systems," Embedded World.
3. G. Tomar, "3D Simulations for Autonomous Driving," MathWorks Technical Articles.
4. A. Angert, "Simulating Autonomous Driving Algorithms for the SAE AutoDrive Challenge," MathWorks Technical Articles, 2022.

## License

[Choose a license, e.g. MIT] — see `LICENSE`.
