# Sensor Architecture

## Core sensors

| Sensor | Measurement | Role in the map |
|---|---|---|
| Microphone array | Sound arrival time, direction, intensity | Sound-source localization and echo analysis |
| Speaker or ultrasonic emitter | Controlled sound pulse | Active echo-based distance and surface mapping |
| IMU | Acceleration and angular rate | Motion and orientation estimation |
| Barometer | Air pressure | Relative altitude estimation |
| Distance sensor | Direct obstacle distance | Validation and close-range obstacle mapping |
| GPS / GNSS | Outdoor position | Outdoor positioning reference |
| Magnetometer | Heading | Outdoor heading reference |
| Optical flow | Ground-relative motion | Indoor horizontal-motion support |
| Camera | Visual imagery | Optional visualization and multimodal fusion |

## Camera-optional architecture

The minimum theoretical configuration is:

```text
Microphone array + emitter + IMU + barometer
```

The camera can be added later as an optional visualization and fusion layer.

## Data flow

```text
Audio acquisition
        ↓
Preprocessing and filtering
        ↓
TDOA / DOA / beamforming
        ↓
Echo and distance estimation
        ↓
Motion and pose estimation
        ↓
Map update
        ↓
Map visualization
```

## Sensor roles

### Microphone array

The microphone array is the primary acoustic sensor. It estimates the direction and intensity of incoming sound using time-difference-of-arrival and beamforming methods.

### Active emitter

The emitter allows the system to create its own sound pulse. The microphone array records the echo, enabling distance and reflector estimation.

### IMU

The IMU records acceleration and rotation. It helps determine the platform’s orientation and short-term motion when each acoustic measurement was taken.

### Barometer

The barometer provides relative altitude information. It helps separate horizontal mapping from vertical movement.

### Distance sensors

ToF or ultrasonic sensors provide direct distance measurements. They are useful for validating acoustic distance estimates and detecting nearby obstacles.

### Camera

The camera is optional. It can provide visual context, assist object recognition, and allow the acoustic map to be overlaid on real-world imagery.
