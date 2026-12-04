# Active Acoustic Echo Theory

## Purpose

Active acoustic mapping emits a known sound pulse and analyzes the returning echoes. This allows the system to estimate the distance and direction of nearby reflecting surfaces.

## Basic echo model

```text
Emitter → surface → microphone array
```

The sound travels from the emitter to the surface and back to the microphone.

The round-trip time is:

\[
\Delta t = \frac{2d}{c}
\]

Therefore:

\[
d = \frac{c \cdot \Delta t}{2}
\]

where:

- \(d\) is the one-way distance to the reflecting surface.
- \(c\) is the speed of sound.
- \( \Delta t \) is the round-trip time.

## Pulse types

| Pulse type | Advantage | Limitation |
|---|---|---|
| Short click | Simple timing | Lower energy, more noise-sensitive |
| Chirp | Better noise resistance and correlation | More complex processing |
| Tone burst | Easy to generate | Can create ambiguity |
| Ultrasonic pulse | Better directivity and resolution | More attenuation in air |
| Frequency-modulated signal | Can improve range resolution | Requires more processing |

## Matched filtering

A matched filter compares the received signal with a known transmitted signal. It is useful for detecting an echo in noise.

For a transmitted signal \(s(t)\), the matched-filter output is:

\[
y(t) = \int s(\tau)x(t+\tau)d\tau
\]

where:

- \(s(t)\) is the known transmitted signal.
- \(x(t)\) is the received signal.
- \(y(t)\) is the correlation output.

A strong peak in \(y(t)\) indicates a likely echo arrival.

## Range resolution

Range resolution is the smallest distance difference that a system can distinguish.

For a simple pulse, approximate range resolution is:

\[
\Delta r \approx \frac{c}{2B}
\]

where:

- \( \Delta r \) is range resolution.
- \(c\) is the speed of sound.
- \(B\) is signal bandwidth.

A wider bandwidth gives better range resolution.

## Direction of echo

A microphone array can estimate the direction from which an echo arrives. Combining time of arrival and direction of arrival can help estimate the position of a reflector.

\[
\text{Reflector estimate} = f(\text{TOA}, \text{DOA}, \text{sensor pose})
\]

Echo time-of-arrival and direction-of-arrival are central features used in acoustic room-geometry estimation. [1137][1138][1140][1141]

## First-order reflections

A first-order reflection is a sound path with one reflection:

```text
Emitter → wall → microphone
```

First-order reflections are usually easier to interpret than higher-order reflections.

## Higher-order reflections

A higher-order reflection involves multiple reflections:

```text
Emitter → wall A → wall B → microphone
```

These echoes can still contain useful information, but they are harder to assign to a specific surface.

## Multipath ambiguity

Multipath occurs when sound reaches the microphone through more than one path. This can create multiple peaks in the received signal.

The system must decide whether each peak is:

- A direct sound
- A first-order echo
- A higher-order echo
- Noise
- Reverberation

## Reverberation

Reverberation creates many overlapping reflections. It can make echo detection difficult, especially in small rooms with hard walls.

## Noise sources

For a UAV-based system, major noise sources include:

- Motor noise
- Propeller noise
- ESC switching noise
- Airflow turbulence
- Structural vibration
- Environmental wind
- Other electronic devices

## Noise mitigation

Theoretical mitigation methods include:

- Emitting distinctive chirps
- Using matched filtering
- Synchronizing measurements with motor state
- Filtering known motor-noise frequencies
- Mounting microphones away from prop wash
- Using multiple measurements and averaging
- Pausing or slowing the drone during measurement
- Using adaptive filtering
- Using machine-learning-based noise suppression
