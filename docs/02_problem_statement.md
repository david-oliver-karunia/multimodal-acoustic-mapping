# Problem Statement

## Problem

Many mapping systems rely on expensive or power-hungry sensors such as LiDAR, stereo cameras, or high-resolution depth cameras. A low-cost UAV may not be able to carry or power these systems.

This research investigates whether acoustic sensing, combined with low-cost motion and distance sensors, can provide a useful supplementary mapping layer.

## Research gap

Acoustic sensing is commonly used for sound-source localization, but it is less commonly explored as part of a low-cost multimodal mapping system for small UAVs.

The research question is whether acoustic measurements can complement, rather than replace, conventional mapping sensors.

## Proposed approach

The proposed approach uses:

1. A microphone array to detect sound direction and intensity.
2. An optional emitter to generate controlled acoustic pulses.
3. An IMU and barometer to estimate motion and orientation.
4. Optional distance sensors to validate acoustic estimates.
5. An optional camera to provide visual context and overlays.
6. A fusion algorithm to combine uncertain measurements into a map.

## Intended output

The intended output is not a photograph. It is a spatial map that may include:

- Sound-source locations
- Sound intensity
- Echo directions
- Estimated reflector positions
- Occupancy probability
- Confidence or uncertainty
- Optional visual overlay
