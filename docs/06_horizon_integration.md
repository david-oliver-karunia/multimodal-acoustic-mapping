# Horizon Integration

## Relationship to Horizon

This repository is an extension of the Horizon autonomous UAV project.

Horizon is the UAV platform under development for autonomous mapping and environmental data collection. This repository is a separate research model focused on acoustic-visual mapping.

## Integration pathway

The acoustic-visual mapping research model may eventually be integrated into Horizon as an additional perception layer.

```text
Horizon UAV platform
        ↓
Flight controller: IMU, attitude, altitude, flight state
        ↓
Companion computer: acoustic processing and sensor fusion
        ↓
Microphone array + emitter
        ↓
Optional camera and distance sensors
        ↓
Acoustic-visual mapping output
```

## Integration requirements

Before integrating this research model into Horizon, the following must be validated:

- Stable synchronized multi-microphone audio acquisition
- Reliable acoustic echo detection
- Accurate IMU and altitude synchronization
- Acceptable performance under propeller and motor noise
- Low enough mass, power use, and computational load for the UAV
- Safe failover behavior if acoustic processing fails
- Validation against direct distance measurements

## Current status

This is a research extension, not an installed Horizon subsystem. No claim is made that Horizon currently uses acoustic-visual mapping in flight.
