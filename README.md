# Acoustic-Visual Mapping Research

**Acoustic-Visual Mapping Research** is a research project investigating whether low-cost acoustic, inertial, and distance sensors can be fused to estimate the structure of an area within a limited range.

The project explores both passive acoustic localization and active acoustic echo mapping. A camera is optional: it may be used later to provide visual context or overlay acoustic information onto images, but it is not required for the core acoustic mapping concept.

This project is an extension of the **Horizon** autonomous UAV project and is intended as a research model rather than a production-ready mapping system.

## Research goal

Investigate whether multiple low-cost sensors can produce a useful spatial map of an area by fusing:

- Microphone-array acoustic measurements
- Sound-source direction and intensity
- Active acoustic echoes
- IMU motion and orientation
- Barometric altitude
- Optional distance sensors
- Optional camera imagery

## Scope

The project focuses on:

- Acoustic source localization
- Acoustic echo-based distance estimation
- Microphone-array beamforming
- Sensor fusion and pose estimation
- 2D occupancy or reflector mapping
- Confidence and uncertainty visualization
- Optional camera-based acoustic overlays

## Status

**Research and prototyping stage.**  
The system is not yet a complete, flight-proven autonomous mapping platform.

## Relationship to Horizon

This repository extends the Horizon autonomous UAV project. Horizon provides the potential UAV platform and flight-system context, while this repository focuses on the acoustic-visual mapping research model, algorithms, experiments, and analysis.

## Repository structure

| Folder | Purpose |
|---|---|
| `docs/` | Research notes, architecture, methods, experiment plans, and references |
| `src/` | Reusable Python source code |
| `notebooks/` | Experimental analysis and visualization |
| `scripts/` | Runnable experiment and data-processing scripts |
| `tests/` | Unit and integration tests |
| `data/` | Small sample data, data documentation, and dataset links |
| `results/` | Generated figures, maps, logs, and experiment outputs |
| `hardware/` | Microphone-array layout, emitter design, wiring, and CAD |

## License

See [`LICENSE`](LICENSE).
