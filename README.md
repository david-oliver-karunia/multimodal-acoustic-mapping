# Acoustic-Visual Mapping Research

**Acoustic-Visual Mapping Research** is a theoretical research project investigating whether low-cost acoustic, inertial, and distance sensors can be fused to estimate the structure of an area within a limited range.

The project explores passive acoustic localization, active acoustic echo mapping, microphone-array theory, sensor fusion, uncertainty modeling, and spatial mapping. A camera is optional: it may later provide visual context or allow acoustic information to be overlaid on images, but it is not required for the core acoustic mapping concept.

This project is an extension of the **Horizon** autonomous UAV project and is a **research model**, not a completed hardware system or production-ready mapping product.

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

This repository focuses on:

- Acoustic propagation and reflection theory
- Time-of-flight, time-difference-of-arrival, and direction-of-arrival
- Microphone-array and beamforming theory
- Active acoustic echo mapping
- Room acoustics and reverberation
- Sensor fusion and pose estimation
- Occupancy, reflector, and probabilistic mapping
- Uncertainty and confidence modeling
- Optional camera-based acoustic overlays
- UAV-specific acoustic challenges

## Status

**Theoretical research and concept-development stage.**

No hardware has been built or flight-tested for this specific research model. The repository documents the theory, proposed architecture, mathematical models, simulation concepts, and future experimental plan.

## Relationship to Horizon

This project is an extension of the Horizon autonomous UAV project.

Horizon is the UAV platform being developed for autonomous mapping and environmental data collection. This repository is a separate theoretical research model that investigates acoustic-visual mapping before any integration into a flying platform.

## Repository structure

| Folder | Purpose |
|---|---|
| `docs/` | Main research documentation and explanations |
| `theory/` | Fundamental theory: acoustics, arrays, filters, fusion, and mapping |
| `concepts/` | Concept explanations and system-design ideas |
| `models/` | Mathematical and conceptual system models |
| `notebooks/` | Future simulations and visual explanations |
| `simulations/` | Simulation design notes and model definitions |
| `references/` | Papers, notes, and reading list |
| `results/` | Future simulation outputs, figures, and maps |

## Important limitation

Acoustic data does not directly create photographic imagery. It can produce a spatial map of sound sources, echoes, reflections, or estimated surfaces. A camera, when included, provides visual context and can display acoustic information as an overlay.

## License

See [`LICENSE`](LICENSE).
