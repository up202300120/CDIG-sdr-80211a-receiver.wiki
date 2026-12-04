# Receiver theory

This page summarizes the Companion receiver at the 3 December 2026 consolidation. The weekly pages retain the earlier prototype designs.

## Short-training detection

The legacy OFDM Short Training Field repeats every 16 samples. At sampling rate $F_s=20$ MHz, the repeats are 0.8 µs apart. Let $W$ be the length of the moving measurement window and let $r[n]$ be the complex IQ stream.

$$
C[n]=\sum_{k=0}^{W-1}r[n-k]r^*[n-k-16],\qquad
E[n]=\sum_{k=0}^{W-1}|r[n-k]|^2
$$

$$
m[n]=\frac{2|C[n]|}{E[n]+E[n-16]},\qquad
\hat{\omega}_c=\frac{\arg C[n]}{16}.
$$

With positive denominator, the normalized metric lies between zero and one. A global amplitude scale cancels from the metric in linear arithmetic. A higher threshold rejects more weakly periodic regions, and a longer window averages noise while spreading the response in time. The baseline uses 48 samples, threshold 0.8 and a three-sample confirmation plateau. The estimated coarse offset is in radians per sample and the receiver corrects by $e^{-jn\hat{\omega}_c}$. The conversion to hertz is $\hat f_c=F_s\hat{\omega}_c/(2\pi)$.

## Long-training alignment

The receiver correlates candidate 64-sample intervals with the known time-domain long training symbol $\ell[k]$. It normalizes the correlation by the two signal norms and searches for two good peaks separated by 64 samples. For complex correlation peaks $L_1$ and $L_2$, the residual offset in radians per sample is $\arg(L_2 L_1^*)/64$.

Sync Long emits the two aligned training vectors, followed by the useful 64 samples of each subsequent 80-sample symbol. The 16 discarded samples are the cyclic prefix. The fixed 64-point FFT yields 312.5 kHz bin spacing. Its occupied bins include 48 data tones and four pilots.

## Channel and phase correction

The constellation branch estimates each occupied bin’s channel with the average of both received long training vectors, divided by the known training value:

$$
\widehat{H}[k]=\frac{Y_{\mathrm{LTF1}}[k]+Y_{\mathrm{LTF2}}[k]}{2X_{\mathrm{LTF}}[k]}.
$$

It divides each received bin by $\widehat H[k]$, fits a phase offset and slope across the four pilots, and emits the 48 corrected data bins. The native decoder uses its own equalizer branch from the same FFT output.

## SIGNAL, DATA and MAC

The native branch decodes the BPSK SIGNAL header and checks the decoded rate, length, parity and reserved/tail bits. Rate selects DATA modulation and coding. The PSDU byte length $L$ determines the DATA symbol count via $N_{\mathrm{SYM}}=\lceil(16+8L+6)/N_{\mathrm{DBPS}}\rceil$, where $N_{\mathrm{DBPS}}$ is the number of uncoded DATA bits per OFDM symbol.

Data symbol decisions pass through deinterleaving, Viterbi decoding and descrambling. Decode MAC validates the FCS and strips it before publishing an 802.11 MAC PDU. Parse MAC adds frame metadata. A CRC-valid frame confirms a recovered MAC packet. Missing preambles, unrecognized SIGNAL headers and frames dropped before CRC checking require an independent expected-frame list to measure end-to-end loss.

## Sources

- [Companion flowgraph](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/434347cf088fe3f6461781f186a3507006b62849/src/CDIG_full.grc)
- [Project guide for SIGNAL and MAC](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/434347cf088fe3f6461781f186a3507006b62849/doc/OFDM%20SIGNAL%20and%20MAC%20Decode%20Guide.pdf)
- [GNU Radio 802.11 reference implementation](https://github.com/bastibl/gr-ieee802-11/tree/maint-3.10)
