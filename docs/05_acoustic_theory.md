# Acoustic Theory

## Sound propagation

Sound travels as a pressure wave. In air, its speed is affected mainly by temperature, humidity, wind, and altitude.

For a theoretical model, assume:

\[
c = 343 \text{ m/s}
\]

at room temperature unless otherwise stated.

## Frequency bands

| Frequency range | Characteristics |
|---|---|
| Low frequency | Long wavelength, more diffraction, less directional |
| Mid frequency | Balanced propagation and reflection behavior |
| High frequency | Shorter wavelength, better resolution, more attenuation |
| Ultrasonic | Often used for controlled ranging and narrow beams |

## Attenuation

Sound intensity decreases with distance due to spreading and absorption.

For an ideal point source in free space, sound intensity decreases approximately with the inverse square of distance:

\[
I \propto \frac{1}{r^2}
\]

where \(r\) is distance from the source.

In a real room, reflections, absorption, interference, and obstacles change this ideal relationship.

## Reflection

A reflected sound wave can be modeled using the law of reflection:

\[
\theta_i = \theta_r
\]

where:

- \( \theta_i \) is the angle of incidence.
- \( \theta_r \) is the angle of reflection.

This ideal model applies best to large, flat, rigid surfaces.

## Absorption and scattering

Surfaces do not reflect all sound perfectly.

- Absorption converts acoustic energy into heat.
- Scattering redirects sound in many directions.
- Diffraction bends sound around edges and obstacles.
- Transmission allows some sound to pass through a material.

A realistic acoustic map must account for the fact that a wall may reflect strongly at one frequency but absorb or scatter sound at another.

## Echoes

An echo is a delayed copy of an emitted sound caused by reflection.

The time delay is:

\[
\Delta t = \frac{2d}{c}
\]

where:

- \( \Delta t \) is the round-trip delay.
- \(d\) is the one-way distance to the reflecting surface.
- \(c\) is the speed of sound.

## Reverberation

Reverberation is the persistence of sound after the original source stops. It is caused by repeated reflections.

Reverberation can be useful because it contains information about room geometry, but it also creates ambiguity because many reflected paths may overlap.

## Room impulse response

A room impulse response describes the acoustic effect of a room on a sound signal.

It contains:

- Direct path arrival
- Early reflections
- Late reverberation
- Frequency-dependent attenuation

The time of arrival and direction of arrival of echoes can be used to infer room geometry. [1137][1138][1141][1142]
