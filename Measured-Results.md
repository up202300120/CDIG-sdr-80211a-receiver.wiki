# Measured results · 4 December 2026

GNU Radio Companion can switch between Pluto, 20 MS/s interleaved little-endian float32 IQ recordings, and seeded synthetic legacy OFDM. Its parameters expose the STF detection threshold, the STF correlation window, and manual Pluto RF gain. Defaults are 0.8, 48 samples, and 64 dB. The FFT uses the 64 useful samples prescribed by legacy OFDM.

## Teacher recordings

Each recording was replayed in full through the receiver. Counts include CRC-valid parsed frames.

| Channel | Center frequency | IQ samples | Valid frames |
|---|---:|---:|---:|
| 36 | 5,180 MHz | 200,000,000 | 645 |
| 6 | 2,437 MHz | 200,000,000 | 174 |
| 100 | 5,500 MHz | 71,204,864 | 402 |
| **Total** | | **471,204,864** | **1,221** |

These counts describe observed traffic. The recordings have no transmitted-frame manifest, so the counts cannot produce an end-to-end loss rate. The files are already at complex baseband, and their center frequencies identify capture context.

## Controlled tests

| Check | Measured result |
|---|---|
| OFDM synchronization and equalization | 165 expected symbols, zero constellation decision errors, and 3.236% maximum RMS EVM. |
| Native MAC decoding | Eleven byte-exact payloads across all eight legacy rates and one bad FCS rejected. |
| Seeded source | 32 of 32 IDs matched and the same seed produced byte-identical IQ. |
| Burst erasure | Erasing four consecutive IQ frame slots left 28 of 32 IDs matched, or 12.5% missing. |
| Live capture pipe | TShark 5.0.0 received eight ordered synthetic MPDUs. |
| Manual gain | A mock Pluto verified requests at 0, 32, 64, and 73 dB. Physical RF gain and over-the-air capture await a Pluto run. |

The known-frame loss monitor compares the generator’s expected IDs with the IDs recovered by the receiver. It computes $N_{\mathrm{missing}}/N_{\mathrm{expected}}$ for a nonempty manifest. A frame missing at any stage contributes to this rate. Its exact loss measurement applies to controlled traffic.

## Parameter sweeps

In the 32-frame synthetic test, a threshold of 0.8 and correlation window of 48 samples recovered all frames. At threshold 1.0, no frames passed the strict comparison against a metric with maximum 1.0. A one-sample window also recovered no frames. Correlation windows of 24, 48, 96, and 128 samples each recovered all 32 frames for this waveform. The tests vary one parameter at a time and use the same seed. They exercise the actual controls under repeatable conditions. The best setting for a live channel depends on its noise, interference, and gain.

The source repository contains the tests and the CachyOS capture procedure.

- [Receiver checks](https://github.com/up202300120/CDIG-sdr-80211a-receiver/tree/main/tests)
- [Live Wireshark guide](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/main/docs/WIRESHARK_TESTING.md)

![Receiver test and parameter-sweep results](https://raw.githubusercontent.com/up202300120/CDIG-sdr-80211a-receiver/0e69d5e46f29b90f8509da98ba7cc88ae5410b71/docs/results/receiver-results.png)

Dashed vertical lines mark the default threshold and correlation window.
