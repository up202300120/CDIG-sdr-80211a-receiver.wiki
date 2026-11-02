# Week 1 · Legacy OFDM

## 2026-11-02 · Legacy OFDM receiver notes

The first notes describe the 20 MHz waveform, including 64 FFT bins, 48 data tones, four pilots and the cyclic prefix. They outline the short-training autocorrelation detector and the frame-start, frame-length and encoding tags used to pass frame context between blocks.

### OFDM symbol and preamble

| Quantity | Value |
|---|---:|
| Sample rate | 20 MS/s |
| FFT size | 64 |
| Active subcarriers | 52, with 48 data tones and 4 pilots |
| Subcarrier spacing | 312.5 kHz |
| Useful symbol | 64 samples, or 3.2 µs |
| Cyclic prefix | 16 samples, or 0.8 µs |
| Complete symbol | 80 samples, or 4 µs |

The central subcarrier is unused. The pilot tones provide known references for tracking phase. The cyclic prefix copies the last 16 samples of the useful symbol to the front, reducing intersymbol interference when the channel delay spread fits within the prefix.

The STF contains ten repetitions of a 16-sample sequence. The LTF contains a 32-sample guard interval followed by two identical 64-sample training symbols. Each field lasts 8 µs at 20 MS/s. The STF supports frame detection. The LTF supports precise symbol timing and channel estimation.

### Receiver flowgraph

One GNU Radio branch multiplies the input by the conjugate of its 16-sample-delayed copy and averages the product with an FIR filter. A parallel branch computes and averages the squared magnitude. Dividing by the power estimate reduces the detector's dependence on input amplitude. The notes describe a 48-sample averaging window and three consecutive samples above the threshold. Stream tags carry the frame start, length, and encoding through the processing chain.

Sources: [d9daa5f](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/d9daa5ffee251ca945c66e47ae9f1d06066f00a7) · [WEEK1CDIG.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/d9daa5ffee251ca945c66e47ae9f1d06066f00a7/WEEK1CDIG.pdf)
