# Microphone Array Theory

## Purpose

A microphone array is a set of microphones placed at known positions. By comparing the signals received by each microphone, the system can estimate the direction and sometimes the distance of a sound source or reflection.

## Time difference of arrival

When a sound reaches two microphones at different times, the time difference is called time difference of arrival, or TDOA.

For two microphones separated by distance \(d\), the maximum possible TDOA occurs when sound arrives from directly along the microphone baseline:

\[
\Delta t_{\max} = \frac{d}{c}
\]

where:

- \( \Delta t_{\max} \) is the maximum time difference.
- \(d\) is the microphone spacing.
- \(c\) is the speed of sound.

## Direction of arrival

The direction of arrival, or DOA, is the direction from which a sound wave reaches the microphone array.

For a simple two-microphone array, the relationship is:

\[
\cos\theta = \frac{c \cdot \Delta t}{d}
\]

where:

- \( \theta \) is the angle between the sound direction and the microphone baseline.
- \(c\) is the speed of sound.
- \( \Delta t \) is the TDOA.
- \(d\) is the microphone spacing.

This simple model has a front-back ambiguity: a sound from the front and a sound from the back can produce the same TDOA. Additional microphones or a non-collinear array layout are needed to resolve this.

## Array geometry

Common array layouts include:

| Layout | Advantage | Limitation |
|---|---|---|
| Linear array | Simple, good for one-dimensional direction | Front-back ambiguity |
| Square array | Estimates direction in two dimensions | Needs careful calibration |
| Circular array | Uniform angular coverage | More complex processing |
| Tetrahedral array | 3D direction estimation | More microphones and calibration |
| Rectangular array | Good for planar acoustic cameras | Larger physical size |

## Spatial resolution

The angular resolution of a microphone array improves with:

- Larger array aperture
- More microphones
- Higher signal-to-noise ratio
- Higher frequency content
- Better time synchronization

However, larger arrays are harder to mount on a small drone and may be affected by vibration and wind.

## Beamforming

Beamforming combines signals from multiple microphones with time delays and weights. This makes the array more sensitive to sound from one direction while reducing sensitivity to other directions.

A basic delay-and-sum beamformer applies:

\[
y(t) = \sum_{n=1}^{N} w_n x_n(t - \tau_n)
\]

where:

- \(y(t)\) is the beamformed output.
- \(N\) is the number of microphones.
- \(w_n\) is the weight for microphone \(n\).
- \(x_n(t)\) is the signal from microphone \(n\).
- \( \tau_n \) is the time delay applied to microphone \(n\).

By changing the delays, the beamformer can electronically “look” in different directions.

## Frequency-domain beamforming

Instead of delaying signals in time, a beamformer can apply phase shifts in the frequency domain. This is often more practical for broadband sound and can be implemented using the Fourier transform.

## Calibration

A real microphone array needs calibration because each microphone may have:

- Different sensitivity
- Different phase response
- Different placement error
- Different noise characteristics

Calibration improves TDOA, DOA, and beamforming accuracy.

## Acoustic cameras

An acoustic camera uses a microphone array, processing algorithms, and often a camera to visualize sound sources. Beamforming creates a sound-intensity map, which can be overlaid on an image. [1095][1097][1100][1103]
