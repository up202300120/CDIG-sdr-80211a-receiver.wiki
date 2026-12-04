# Historical results

GNU Radio 3.10.12 with a 20 MHz sample rate. The values below come from the project README for 3 December 2026.

| Input | Result |
|---|---|
| Generated IQ, original graph | 165 expected symbols, zero constellation decision errors, worst RMS EVM 3.24% |
| Generated IQ, full Companion graph | All eight legacy OFDM rates passed. Eleven byte-exact MAC frames and one rejected bad FCS. |
| ADALM-Pluto USB, 2462 MHz | 30,000,000 IQ samples and 18 CRC-valid frames (7 Block ACK, 6 RTS, 5 CTS). |

The first result checks constellation recovery. The second adds a byte-level MAC oracle. The live sample demonstrates legacy-frame reception. USB overflows may have interrupted the capture, and the number of frames transmitted was unknown.

Source: [434347c](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/434347cf088fe3f6461781f186a3507006b62849) · [README.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/434347cf088fe3f6461781f186a3507006b62849/README.md) · [CDIG_full.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/434347cf088fe3f6461781f186a3507006b62849/src/CDIG_full.grc)
