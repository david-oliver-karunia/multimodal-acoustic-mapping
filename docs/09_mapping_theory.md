# Mapping Theory

## Purpose

Mapping converts individual sensor measurements into a spatial representation of an environment.

An acoustic mapping system does not directly create a visual image. It creates a map of sound sources, echoes, reflectors, or probable occupied space.

## Map types

| Map type | What it represents | Best use |
|---|---|---|
| Sound-intensity map | Direction and strength of sound | Locating sound sources |
| Direction map | Estimated angle of arrival | Sound-source localization |
| Reflector map | Locations of sound-reflecting surfaces | Wall and obstacle detection |
| Occupancy grid | Probability that a cell contains an obstacle | Navigation and obstacle avoidance |
| Point cloud | Individual estimated 3D points | 3D geometry |
| Voxel map | 3D grid of occupied or free space | 3D navigation |
| Confidence map | Reliability of each map region | Uncertainty-aware mapping |

## Occupancy grid

An occupancy grid divides space into cells.

Each cell may have a probability of being occupied:

\[
P(\text{occupied})
\]

A simple three-state model is:

```text
Unknown
Free
Occupied
```

A probabilistic model can instead store:

\[
P(\text{occupied} \mid \text{measurements})
\]

Occupancy grids are limited by the platform’s position uncertainty: if the platform does not know where it is, it cannot accurately assign measurements to grid cells. [1146]

## Bayesian update

A Bayesian occupancy-grid update uses prior and new evidence:

\[
P(\text{occupied} \mid z) =
\frac{P(z \mid \text{occupied})P(\text{occupied})}
{P(z)}
\]

where:

- \(z\) is a new measurement.
- \(P(\text{occupied})\) is the prior occupancy probability.
- \(P(z \mid \text{occupied})\) is the likelihood of the measurement if the cell is occupied.
- \(P(\text{occupied} \mid z)\) is the updated probability.

## Log-odds update

Many occupancy-grid systems use log-odds:

\[
l_t = l_{t-1} + \log\left(\frac{P(\text{occupied} \mid z)}
{1 - P(\text{occupied} \mid z)}\right)
\]

This makes repeated measurements accumulate evidence efficiently.

## Reflector mapping

A reflector map estimates where sound-reflecting surfaces are located.

For an active system, each echo provides:

- Time of arrival
- Direction of arrival
- Emitter position
- Microphone-array position
- Platform pose

These values can be used to estimate a possible reflector location.

## Room-geometry estimation

A room impulse response contains information about the direct path and reflections. The time of arrival of an echo is proportional to the reflected path length, while the direction of arrival is related to the direction of the reflected wave. [1137][1138][1141]

## Map resolution

Map resolution is limited by:

- Microphone-array angular resolution
- Time-measurement resolution
- Speed of sound
- Platform pose uncertainty
- Reverberation
- Noise
- Surface reflectivity

A finer grid does not automatically create a more accurate map. If the measurements are uncertain, a finer grid may only make uncertainty more visible.

## Map uncertainty

A good map should not only show where obstacles may be. It should also show how confident the system is.

A cell may be labeled:

```text
High confidence occupied
Low confidence occupied
Unknown
Probably free
High confidence free
```

Uncertainty-aware occupancy maps explicitly represent occupancy probability and estimation uncertainty. [1139][1144][1148]
