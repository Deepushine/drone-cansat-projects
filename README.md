# Drone & CanSat Projects (Indian Space Labs Internship)

Collection of drone/CanSat projects from Summer Internship at Indian Space Labs, Thiruvananthapuram (Jun–Jul 2026).

## Projects

### 1. PX4 PID Control & Tuning (`px4-pid-tuning/`)
- **Systematic tuning**: Ziegler-Nichols → manual refinement for rate/attitude/position loops
- **Performance**: <5% overshoot, 1.5s settling time on custom quadcopter (Pixhawk 6C, PX4)
- **GPS-Denied Navigation**: Optical flow + LiDAR fusion (PX4 EKF2) for indoor hover, drift <0.2m/min
- **Tech**: PX4, ROS 2 (Micro-XRCE-DDS), Gazebo, STM32H7

### 2. Custom Ground Control Station (`gcs-qt-mavsdk/`)
- **Qt/QML + MAVSDK** application (separate repo: `gcs-px4-drones`)
- Real-time telemetry plots, parameter tree (100+ params), mission editor
- Log download/analysis, joystick offboard control
- **Tested**: 35+ autonomous flights, zero link loss at 500m (915MHz SiK Radio)
- Latency <100ms, heartbeat monitoring, auto-reconnect, parameter write verification

### 3. CanSat Project (`cansat-gcs/`)
- **GCS for telemetry dashboard**, parachute deploy command, recovery GPS
- Successful launch at 1km altitude
- MAVLink telemetry, real-time plotting, automated recovery sequence

### 4. Simulation Environments (`simulation/`)
- **Gazebo**: PX4 SITL with custom quadcopter model
- **Isaac Sim**: Photorealistic simulation for perception testing

## Repository Structure

```
drone-cansat-projects/
├── px4-pid-tuning/
│   ├── config/              # PX4 parameter files (tuned)
│   ├── scripts/             # Tuning scripts, log analysis
│   ├── logs/                # Flight logs (ULog)
│   └── docs/                # Tuning methodology, results
├── gcs-qt-mavsdk/
│   └── (see separate repo: gcs-px4-drones)
├── cansat-gcs/
│   ├── src/                 # Qt/QML GCS for CanSat
│   ├── firmware/            # CanSat flight firmware (STM32)
│   ├── hardware/            # PCB, enclosure designs
│   └── docs/                # Mission profile, recovery procedure
├── simulation/
│   ├── gazebo/
│   │   ├── models/          # Custom quadcopter SDF/URDF
│   │   ├── worlds/          # Gazebo worlds
│   │   └── launch/          # ROS 2 launch files
│   └── isaac_sim/
│       ├── assets/          # USD assets
│       ├── extensions/      # Isaac Sim extensions
│       └── scenarios/       # Perception test scenarios
├── hardware/
│   ├── px4-config/          # PX4 board config, mixer files
│   ├── stm32-firmware/      # STM32H7 bare-metal / FreeRTOS
│   └── pcb/                 # Custom flight controller / payload PCBs
└── docs/
    ├── pid_tuning_guide.md
    ├── gcs_architecture.md
    ├── cansat_mission.md
    └── simulation_setup.md
```

## Quick Start

### PX4 PID Tuning

```bash
# Clone PX4 firmware
git clone https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot

# Apply tuned parameters
cp ../drone-cansat-projects/px4-pid-tuning/config/* ROMFS/px4fmu_common/init.d-posix/

# Build and flash
make px4_fmu-v6c_default upload
```

### Gazebo Simulation

```bash
# Install PX4 Gazebo
git clone https://github.com/PX4/PX4-Gazebo.git
cd PX4-Gazebo

# Add custom models
ln -s ../drone-cansat-projects/simulation/gazebo/models/* models/

# Run SITL
make px4_sitl gz_x500
```

### CanSat GCS

```bash
cd cansat-gcs
mkdir build && cd build
cmake .. && make
./cansat_gcs --serial /dev/ttyUSB0 --baud 57600
```

## Hardware

| Component | Specification |
|-----------|---------------|
| Flight Controller | Pixhawk 6C (STM32H7) |
| Companion Computer | Raspberry Pi 4 / Jetson Orin Nano |
| Telemetry Radio | 915MHz SiK Radio (500m+ range) |
| Optical Flow | PMW3901 |
| LiDAR | TFmini-S / Benewake |
| GPS | u-blox M9N (dual) |
| CanSat MCU | STM32H743 (FreeRTOS) |

## Flight Test Results

| Metric | Target | Achieved |
|--------|--------|----------|
| Rate loop overshoot | <10% | 3.2% |
| Attitude loop overshoot | <5% | 2.8% |
| Position loop settling | <2s | 1.5s |
| GPS-denied drift | <0.5m/min | 0.18m/min |
| Link loss (500m) | 0 | 0/35 flights |
| GCS latency | <100ms | 42ms avg |

## CI/CD

GitHub Actions (`.github/workflows/`):
- `px4-build.yml` — PX4 firmware build, static analysis
- `gcs-build.yml` — Qt GCS build, test
- `cansat-build.yml` — STM32 firmware build, hardware test
- `simulation-test.yml` — Gazebo/Isaac Sim headless test

## Documentation

- [PID Tuning Guide](docs/pid_tuning_guide.md) — Step-by-step Ziegler-Nichols + manual refinement
- [GCS Architecture](docs/gcs_architecture.md) — Qt/QML + MAVSDK design patterns
- [CanSat Mission](docs/cansat_mission.md) — 1km launch, recovery procedure
- [Simulation Setup](docs/simulation_setup.md) — Gazebo + Isaac Sim for CI

## License

MIT License — see [LICENSE](LICENSE)

## Contact

Deepu Shine — deepushine91@gmail.com — [LinkedIn](https://www.linkedin.com/in/deepu-shine-b27116273)

---

*Developed during Summer Internship at Indian Space Labs, Thiruvananthapuram (Jun–Jul 2026)*