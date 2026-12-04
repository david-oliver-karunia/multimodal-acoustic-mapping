# Project Overview

## Purpose

Acoustic-Visual Mapping Research investigates whether low-cost acoustic and motion sensors can be combined to build a useful spatial map of an area within a limited range.

The system may use a microphone array to estimate the direction and intensity of sound sources or echoes. It may also emit controlled sound pulses and analyze returning echoes to estimate distances to nearby surfaces.

A camera is optional. When included, it can provide a visual reference image and allow acoustic information to be displayed as an overlay.

## Research model

```text
Microphone array
        ↓
Acoustic direction / intensity / echo data

IMU + barometer
        ↓
Motion and orientation

Optional distance sensors
        ↓
Direct range validation

Optional camera
        ↓
Visual context and acoustic overlay

Fusion algorithm
        ↓
2D or 3D spatial map
```

## Theoretical focus

This repository is theoretical. It focuses on explaining:

- How sound travels and reflects.
- How microphone arrays estimate sound direction.
- How emitted pulses and echoes can indicate distance.
- How motion sensors place measurements in a shared map.
- How uncertainty affects mapping quality.
- How a camera can optionally improve interpretation.

## Relationship to Horizon

This is an extension of the Horizon autonomous UAV project.

Horizon is the UAV platform being developed for autonomous mapping and environmental data collection. This repository is a separate theoretical research model that investigates the acoustic-visual mapping concept before it is integrated into a flying platform.

## Current status

This project is theoretical and under development. It is not a complete, flight-proven autonomous mapping system.

## Non-goals

This project does not currently claim to:

- Replace LiDAR with sound alone
- Produce photographic imagery from sound
- Provide centimeter-level 3D mapping
- Operate reliably in a noisy drone environment without further research
- Be a finished autonomous UAV product
