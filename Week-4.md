# Week 4 · Symbol alignment

## 2026-11-15 · LTF alignment and FFT input vectors

The report derives symbol timing from strong matched-filter peaks spaced by approximately 64 samples. It describes the 16-sample cyclic prefix and grouping useful samples into 64-element vectors for the FFT. This commit added the report.

### Matched filtering and vectorization

The report correlates the incoming signal with the known 64-sample long training sequence. It ranks the strongest peaks by correlation magnitude and looks for a pair about 64 samples apart. The reference C++ implementation discussed in the report also considers separations of 63 and 65 samples.

Adding 64 samples to the later training peak locates the end of the repeated long training symbols. For each subsequent 80-sample OFDM symbol, synchronization removes the 16-sample cyclic prefix. Stream to Vector groups the remaining samples into length-64 complex vectors. The 64-point FFT then converts each vector to its subcarrier representation.

Sources: [027ebe0](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/027ebe00bfc49a7ad415fc1222d3c824190b3e83) · [Week_4____OFDM_Sync_long-1.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/027ebe00bfc49a7ad415fc1222d3c824190b3e83/Week_4____OFDM_Sync_long-1.pdf)

## 2026-11-18 · Embedded Python Sync Short implementation

The project added a GNU Radio Companion flowgraph containing an embedded Python Sync Short implementation. This is the implementation milestone recorded after the Week 4 report.

Sources: [62f92a3](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/62f92a37a189139b3ff5ab2455dd414af5b3b955) · [CDIGPROJ.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/62f92a37a189139b3ff5ab2455dd414af5b3b955/CDIGPROJ.grc)
