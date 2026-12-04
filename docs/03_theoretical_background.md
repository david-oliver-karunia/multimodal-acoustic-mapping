# Theoretical Background

## Sound as a pressure wave

Sound is a mechanical pressure wave that travels through a medium. In air, its speed depends mainly on temperature.

At approximately 20 degrees Celsius, the speed of sound in air is about 343 meters per second.

\[
c \approx 331.3 + 0.606T
\]

where:

- \(c\) is the speed of sound in meters per second.
- \(T\) is air temperature in degrees Celsius.

## Wavelength and frequency

The relationship between frequency, wavelength, and sound speed is:

\[
\lambda = \frac{c}{f}
\]

where:

- \(\lambda\) is wavelength.
- \(c\) is the speed of sound.
- \(f\) is frequency.

Lower-frequency sound has longer wavelengths and tends to diffract around obstacles more easily. Higher-frequency sound has shorter wavelengths and provides better spatial resolution, but it attenuates more quickly in air.

## Reflection

When sound meets a surface, part of its energy may be reflected. The amount and direction of reflection depend on:

- Surface material
- Surface roughness
- Angle of incidence
- Frequency
- Object shape
- Environmental conditions

Hard, flat surfaces such as walls tend to reflect more sound. Soft, porous, or irregular surfaces tend to absorb or scatter more sound.

## Echoes

An echo is a reflected sound wave. If a pulse is emitted and its echo returns after time \( \Delta t \), the approximate distance to the reflecting surface is:

\[
d = \frac{c \cdot \Delta t}{2}
\]

The division by two accounts for the sound traveling to the surface and returning.

## Room impulse response

A room impulse response describes how a room changes a sound signal over time. It includes:

- The direct sound path
- Early reflections
- Later reverberation
- Frequency-dependent absorption

The time of arrival of an echo is related to the length of its reflected propagation path, while the direction of arrival describes the direction from which the reflected wave reaches the receiver. [1137][1138]

## Reverberation

Reverberation occurs when sound reflects repeatedly between surfaces. It can create multiple echoes and make it difficult to distinguish the direct sound from reflected sound.

Reverberation is a major challenge for acoustic mapping because it can produce false detections or overlap with real echoes.

## Signal-to-noise ratio

Signal-to-noise ratio describes how strong a useful signal is compared with background noise.

A high signal-to-noise ratio makes it easier to detect a sound source or echo. A low signal-to-noise ratio makes detection uncertain and can produce false estimates.

## Why sensor fusion is needed

No single low-cost sensor provides complete mapping information:

- A microphone array can estimate direction but may not measure distance.
- An IMU can estimate motion but drifts over time.
- A barometer estimates altitude but is affected by airflow.
- A distance sensor gives direct range but has a limited field of view.
- A camera gives visual detail but needs light.

Fusion combines these imperfect measurements into a more useful estimate.
