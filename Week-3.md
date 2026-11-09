# Week 3 · Frequency offset

## 2026-11-09 · Frequency-offset correction and delayed input

The report describes STF-based carrier-offset estimation from the phase of a lag-16 correlation and separates it from LTF-based symbol alignment. The reported adjustable inputs include the estimation length and a 240-sample delay. For the report’s correlation convention $P=\sum_n r[n]r^*[n+16]$, the correction is $r[n]e^{jn\angle P/16}$. The phase increment is in radians per sample.

### Carrier frequency estimate

A frequency mismatch between the transmit and receive oscillators rotates the received samples. The report estimates the rotation over the STF by comparing samples 16 apart.

$$
P=\sum_{n=0}^{N_{\mathrm{short}}-17}s[n]s^*[n+16],\qquad
\phi=\frac{\arg P}{16},\qquad
s_{\mathrm{corrected}}[n]=s[n] e^{jn\phi}.
$$

Here $\phi$ is the correction in radians per sample. The sign follows the order of the conjugation in the correlation. The report identifies the estimation length, 16-sample lag, and 240-sample delay in that design. Changing the delay affects the alignment of the synchronization inputs. The following stage uses matched filtering against the LTF to establish symbol timing.

Sources: [e9ea1cd](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/e9ea1cdbd2a2b3d01fb57ebb5a2a26878a8d7a0a) · [cdigweek3.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/e9ea1cdbd2a2b3d01fb57ebb5a2a26878a8d7a0a/cdigweek3.pdf)
