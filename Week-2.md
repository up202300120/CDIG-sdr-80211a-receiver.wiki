# Week 2 · Sync Short

## 2026-11-08 · Short-training correlation

The report documents the 16-sample STF repetition, a 48-tap moving correlation and power estimate, and a detection rule of three consecutive samples above the threshold. It discusses missed frames and false detections. The threshold experiment was still planned when the report was uploaded.

### Detection metric and implementation

For complex baseband samples $s[n]$ and a window of $W$ samples, the report defines

$$
a[n]=\sum_{k=0}^{W-1}s[n+k]s^*[n+k+16],\qquad
p[n]=\sum_{k=0}^{W-1}|s[n+k]|^2,\qquad
c[n]=\frac{|a[n]|}{p[n]}.
$$

The two flowgraph FIR filters use 48 unit-valued taps and decimation one. Their moving sums estimate the lag-16 correlation and signal power. Sync Short declares a detection if $c[n],c[n+1],c[n+2]>T$, then forwards a fixed number of samples for downstream processing.

A loose threshold can increase false detections. A strict threshold can miss valid frames. Fixed-length forwarding can also hide a closely following frame. The report documents the prototype and its planned threshold experiment. The later [measured results](https://github.com/up202300120/CDIG-sdr-80211a-receiver/wiki/Measured-Results) document the completed sweep.

Sources: [0db0438](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/0db0438f7f7b4a27c15115d157f3451f1f6caf15) · [Week_2____OFDM_Sync_Short.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/0db0438f7f7b4a27c15115d157f3451f1f6caf15/Week_2____OFDM_Sync_Short.pdf)
