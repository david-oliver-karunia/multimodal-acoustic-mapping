# Sensor Fusion

## Purpose

This document describes how measurements from the microphone array, IMU, barometer, optional distance sensors, and optional camera are combined into a spatial map.

The goal is not simply to collect data from many sensors. The goal is to combine uncertain measurements into a more reliable estimate of the environment.

## Sensor roles

| Sensor | Provides | Limitation |
|---|---|---|
| Microphone array | Sound direction, arrival time, intensity, echo direction | Noise, reflections, limited angular resolution |
| Emitter | Controlled sound pulse | Requires synchronization and noise control |
| IMU | Acceleration and angular rate | Drifts over time |
| Barometer | Relative altitude | Sensitive to airflow and pressure changes |
| Distance sensor | Direct range to a surface | Limited field of view and range |
| GPS | Outdoor position | Unavailable or inaccurate indoors |
| Magnetometer | Heading | Unreliable near motors and metal |
| Camera | Visual appearance and structure | Needs light; optional in this research |

## Fusion model

```text
Acoustic measurement
        +
Motion and orientation
        +
Optional range measurement
        ↓
Estimated surface / sound-source position
        ↓
Map update with confidence
```

## Coordinate frames

Use at least three coordinate frames:

1. **Sensor frame** — relative to the microphone array or distance sensor.
2. **Body frame** — relative to the drone or robot.
3. **World frame** — a fixed local map frame.

Every acoustic measurement must be transformed from the sensor frame into the world frame using the current estimated pose.

```text
World position =
Drone position
+ Rotation from body to world
+ Microphone / sensor offset
```

## Acoustic measurement

### Passive mode

In passive mode, the system listens for existing sounds.

```text
Microphone array → TDOA / DOA → sound-source direction and intensity
```

This produces a direction and confidence value, but not necessarily a distance.

### Active mode

In active mode, the system emits a pulse and records echoes.

```text
Emitter pulse → microphone array echo → time of flight → estimated distance
```

The approximate distance is:

\[
d = \frac{c \cdot \Delta t}{2}
\]

where:

- \(d\) is the estimated distance to the reflecting surface.
- \(c\) is the speed of sound.
- \(\Delta t\) is the time between emitting the pulse and receiving the echo.
- The division by two accounts for the sound traveling to the surface and back.

## Pose estimation

The IMU provides high-rate short-term motion, while the barometer and optional distance sensors provide corrections.

A basic fusion approach is:

```text
IMU → predict motion between measurements
Acoustic / distance measurement → update position or map
```

For a first prototype, use a simple complementary filter or Kalman-filter-style update. More advanced versions can use an Extended Kalman Filter (EKF), error-state Kalman filter (ESKF), or factor-graph optimizer.

Research systems commonly fuse IMU data with acoustic range or localization measurements using Kalman-filter-based methods. [1122][1126][1135]

## Map representation

Start with a 2D occupancy grid:

```text
Grid cell value:
- Unknown
- Free
- Probably occupied
- Occupied
- Uncertain
```

Each acoustic or distance observation updates one or more cells. The map should store both the estimated state and its confidence.

Later, the project can move to:

- 2D reflector map
- 3D point cloud
- 3D voxel map
- Probabilistic occupancy grid
- Acoustic intensity map
- Camera-overlaid acoustic map

## Confidence and uncertainty

Every map update should include confidence. Do not treat every acoustic result as equally reliable.

Confidence may decrease when:

- The sound is weak.
- Multiple echoes overlap.
- The microphone array has a poor signal-to-noise ratio.
- The IMU estimate has drifted.
- The drone is moving quickly.
- The distance sensor and acoustic estimate disagree.
- The measurement occurs in a highly reflective or reverberant room.

## Camera fusion

The camera is optional.

If included, it can:

- Provide a visual reference image.
- Help identify walls, objects, and landmarks.
- Support visual odometry.
- Overlay acoustic intensity or confidence data onto the image.
- Validate whether an acoustic detection corresponds to a visible surface.

The camera should not be treated as the only source of truth. It is one additional measurement source.

## Failure cases

Document these failure cases:

- Strong motor or propeller noise.
- Reverberation in small rooms.
- Multiple reflections.
- Moving sound sources.
- Weak echoes from soft surfaces.
- IMU drift.
- Magnetometer interference.
- Poor synchronization between audio and motion data.
- False echoes from the drone body or propellers.

## Implementation stages

### Stage 1: Offline fusion

Record sensor data, then process it later on a computer.

### Stage 2: Real-time prototype

Process data live on a Raspberry Pi or ESP32-S3.

### Stage 3: Stationary drone test

Mount the system on a stationary drone and test acoustic mapping.

### Stage 4: Low-speed flight test

Test the system during slow, controlled flight.

### Stage 5: Integrated Horizon test

Integrate the validated system into the Horizon platform.
