# Experiment Plan

## Purpose

This document defines the experiments needed to evaluate whether low-cost acoustic and motion sensors can produce a useful spatial map of an area.

Each experiment should have a clear goal, procedure, expected result, and method for measuring success.

## General test environment

Start with controlled indoor tests before attempting drone flight.

Recommended environment:

- A small, quiet room
- Known wall positions
- A tape measure or laser distance meter for reference
- A stationary test rig before flight
- Low background noise
- Repeatable microphone-array orientation

## Metrics

| Metric | What it measures | Target |
|---|---|---|
| Direction error | Difference between estimated and true sound direction | To be defined after baseline testing |
| Distance error | Difference between estimated and measured distance | To be defined after baseline testing |
| Map overlap | Agreement between generated map and reference map | To be defined after baseline testing |
| False-positive rate | Incorrect obstacles or sound sources | Minimize |
| Missed-detection rate | Real surfaces or sources not detected | Minimize |
| Processing latency | Time from measurement to map update | To be defined after prototype testing |
| Repeatability | Consistency across repeated trials | To be defined after baseline testing |

Do not invent numerical targets before collecting baseline data. First measure what the prototype can actually do, then set realistic improvement targets.

## Experiment 1: Microphone-array validation

### Goal

Verify that the microphone array can detect a known sound source and estimate its direction.

### Setup

```text
Known speaker position
        ↓
Microphone array
        ↓
TDOA / DOA estimation
        ↓
Estimated direction
```

### Procedure

1. Place the microphone array on a stable non-moving surface.
2. Place a speaker at several known positions.
3. Play a repeatable test sound.
4. Record synchronized audio from all microphones.
5. Calculate TDOA and direction of arrival.
6. Compare the estimated direction with the true direction.
7. Repeat each position at least 10 times.

### Success criterion

The system should consistently identify the correct general direction of the sound source, with error measured against the known position.

## Experiment 2: Active echo distance test

### Goal

Determine whether an emitted pulse and returning echo can estimate distance to a wall.

### Setup

```text
Emitter → wall → microphone array
```

### Procedure

1. Place the emitter and microphone array at a known distance from a flat wall.
2. Emit a short, repeatable chirp or pulse.
3. Record the returning echo.
4. Calculate time of flight.
5. Convert time of flight to distance.
6. Compare the estimate with a tape-measure or laser-distance-meter reading.
7. Repeat at several distances.

### Success criterion

The acoustic distance estimate should be compared with the direct measurement. Record error, repeatability, and the maximum reliable distance.

## Experiment 3: Reflection direction test

### Goal

Determine whether the microphone array can estimate the direction of a reflection.

### Setup

```text
Emitter
   ↓
Wall
   ↓
Reflected echo
   ↓
Microphone array
```

### Procedure

1. Place a flat wall at a known position.
2. Emit a pulse toward the wall.
3. Record the echo.
4. Estimate the echo direction using the microphone array.
5. Compare the result with the known wall geometry.
6. Repeat with different wall angles.

### Success criterion

The system should detect the echo and estimate a direction consistent with the known wall position.

## Experiment 4: IMU and pose validation

### Goal

Measure how accurately the IMU, barometer, and optional positioning sensors track movement.

### Procedure

1. Record IMU and barometer data while the platform is stationary.
2. Move the platform along a known path.
3. Rotate the platform by known angles.
4. Compare estimated motion and orientation with reference measurements.
5. Measure drift over time.

### Success criterion

Determine the usable time window before pose drift becomes too large for mapping.

## Experiment 5: Sensor synchronization

### Goal

Verify that audio, IMU, barometer, and distance-sensor data are aligned in time.

### Procedure

1. Generate a simultaneous event, such as an emitter pulse and an IMU timestamp.
2. Record all sensor streams.
3. Measure the timing offset between streams.
4. Correct the offset in software.
5. Repeat after restarting the system.

### Success criterion

The timing offset should be known, repeatable, and small enough not to distort the acoustic map.

## Experiment 6: Static 2D mapping

### Goal

Create a 2D map while the sensor platform remains stationary.

### Setup

```text
Known room layout
        ↓
Microphone array + emitter
        ↓
Echo measurements
        ↓
2D map
```

### Procedure

1. Place the system in a known room.
2. Measure the real wall positions.
3. Emit pulses in several directions.
4. Record echoes.
5. Generate a 2D reflector or occupancy map.
6. Compare the generated map with the real room layout.

### Success criterion

The map should identify the general location of major walls or reflective surfaces.

## Experiment 7: Moving-platform mapping

### Goal

Test whether movement improves map coverage without making the map inconsistent.

### Procedure

1. Move the platform slowly along a known path.
2. Record acoustic, IMU, barometer, and distance-sensor data.
3. Fuse the measurements into a map.
4. Compare the result with the known room layout.
5. Repeat at different speeds.

### Success criterion

Movement should increase coverage without causing major map distortion.

## Experiment 8: Noise-robustness test

### Goal

Measure how motor, propeller, and environmental noise affect acoustic mapping.

### Procedure

1. Perform the same mapping test with motors off.
2. Repeat with motors on at low throttle.
3. Repeat at higher throttle.
4. Record signal-to-noise ratio, echo-detection rate, and map quality.
5. Compare all cases.

### Success criterion

Determine the maximum motor noise level at which acoustic mapping remains usable.

## Experiment 9: Optional camera overlay

### Goal

Evaluate whether a camera improves interpretation of the acoustic map.

### Procedure

1. Record synchronized camera and acoustic data.
2. Generate an acoustic map.
3. Overlay the acoustic map on the camera image.
4. Compare acoustic detections with visible surfaces.
5. Record agreement and disagreement cases.

### Success criterion

The camera should improve interpretation or validation, but it is not required for the core acoustic mapping concept.

## Experiment 10: Horizon integration test

### Goal

Determine whether the research model can operate on the Horizon UAV platform.

### Procedure

1. Mount the sensor package on Horizon.
2. Power and communicate with the companion computer.
3. Record acoustic and flight data during a controlled hover or slow flight.
4. Check mass, power consumption, vibration, and thermal behavior.
5. Evaluate whether the acoustic map remains usable.

### Success criterion

The system must not compromise flight safety, control, power budget, or structural integrity.

## Data to record

For every experiment, save:

- Raw microphone audio
- Emitter trigger time
- IMU data
- Barometer data
- Distance-sensor readings
- GPS data, if outdoors
- Camera frames, if used
- Timestamps
- Room geometry
- True wall positions
- True sound-source positions
- Environmental noise level
- Motor RPM or throttle
- Battery voltage
- Notes about failures and anomalies

## Documentation rule

After every experiment, create a short result note:

```text
Experiment number
Date
Goal
Setup
Procedure
Data collected
Problems encountered
Results
Interpretation
Next steps
```

## Research principle

Do not claim that acoustic mapping works until it has been tested against a known reference. The purpose of these experiments is to measure real performance, identify limitations, and improve the system based on evidence.
