# 2–3 December · SIGNAL, DATA and MAC


## 2026-12-02 · Independent SIGNAL decoding tests

The SIGNAL change adds a Viterbi decoder, integrates SIGNAL handling into the native equalizer and adds an independent C++ test. The report records eight passing RATE cases, with real-IQ receiver integration still pending in that report.

Sources: [b63d1d2](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/b63d1d21d855a9386bf6971bd4de1448838dcdfe) · [OFDM_SIGNAL.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/b63d1d21d855a9386bf6971bd4de1448838dcdfe/docs/OFDM_SIGNAL.md) · [test_signal_integration.cpp](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/b63d1d21d855a9386bf6971bd4de1448838dcdfe/tests/ofdm_signal/test_signal_integration.cpp)


## 2026-12-03 · Pluto synchronization debugging

The commit records Sync Short and Sync Long debugging with Pluto and identifies the equalizer as still needing debugging. It changes the flowgraph and includes generated Python files and a replacement equalizer note.

Sources: [4001b39](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/4001b39996c57f2c7f0135c6ef7cab46e2c0fc97) · [CDIG_corrected.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/4001b39996c57f2c7f0135c6ef7cab46e2c0fc97/src/CDIG_corrected.grc)


## 2026-12-03 · Document DATA loopback results

The DATA guide records a Companion loopback with consecutive DATA sequence numbers and the expected payload. This diff adds documentation. The recorded result is a manual loopback check.

Sources: [a80a448](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/a80a44836f627ac1db2509d1224997696bb5428f) · [OFDM_DATA.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/a80a44836f627ac1db2509d1224997696bb5428f/docs/OFDM_DATA.md)


## 2026-12-03 · Document and revise MAC parsing

The MAC guide documents the decoder-to-parser PDU contract and receiver-side header fields. The commit revises MAC parsing and updates the README.

Sources: [ea41c6b](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/ea41c6b188675d7563f8a949bad452a5aa2913d1) · [MAC_LAYER.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/ea41c6b188675d7563f8a949bad452a5aa2913d1/docs/MAC_LAYER.md) · [parse_mac.cc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/ea41c6b188675d7563f8a949bad452a5aa2913d1/lib/parse_mac.cc)


## 2026-12-03 · Integrate native receive sources

The integration adds the native OFDM and MAC sources, headers, CMake files and SIGNAL, DATA and MAC documentation to its branch.

Sources: [5d47950](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/5d479509fb61788e350dfb00a648e6e78752452d) · [decode_mac.cc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/5d479509fb61788e350dfb00a648e6e78752452d/lib/decode_mac.cc) · [frame_equalizer_impl.cc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/5d479509fb61788e350dfb00a648e6e78752452d/lib/frame_equalizer_impl.cc) · [parse_mac.cc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/5d479509fb61788e350dfb00a648e6e78752452d/lib/parse_mac.cc)


## 2026-12-03 · Document the integrated receiver

The README update documents the integrated OFDM and MAC implementation. The diff changes only the README.

Sources: [ed0f034](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/ed0f03467340e093cdc27633cff743685083e72b) · [README.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/ed0f03467340e093cdc27633cff743685083e72b/README.md)


## 2026-12-03 · Test the Pluto flowgraph and equalizer

The tested Pluto flowgraph adds the generated-IQ receiver check for synchronization and constellation decisions. The commit updates the Companion graphs and README.

Sources: [a89c389](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/a89c389d02650a7f2daec934da595fcb9b92f849) · [check_receiver.py](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/a89c389d02650a7f2daec934da595fcb9b92f849/tests/check_receiver.py) · [CDIG.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/a89c389d02650a7f2daec934da595fcb9b92f849/src/CDIG.grc)


## 2026-12-03 · Merge native decoding and Pluto receiver

The integration merge combines the tested Pluto receiver with native SIGNAL and MAC decoding.

Sources: [84add47](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/84add47648ed14689adb246b6a19848196586696) · [README.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/84add47648ed14689adb246b6a19848196586696/README.md)


## 2026-12-03 · Document SIGNAL and MAC receive blocks

The guide describes the FFT-to-PDU path, the SIGNAL and MAC block interfaces, the legacy rates and the generated-IQ and Pluto checks.

Sources: [4858ab7](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/4858ab74902a0894feb676e9c3eb65ca50582298) · [OFDM SIGNAL and MAC Decode Guide.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/4858ab74902a0894feb676e9c3eb65ca50582298/doc/OFDM%20SIGNAL%20and%20MAC%20Decode%20Guide.pdf) · [README.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/4858ab74902a0894feb676e9c3eb65ca50582298/README.md)


## 2026-12-03 · Consolidate Companion receiver and archive results

The Companion graph incorporates the native decoder pipeline and supersedes the Python launcher. The README records the historical generated-IQ and Pluto checks. The results page preserves the figures and their scope.

Sources: [434347c](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/434347cf088fe3f6461781f186a3507006b62849) · [README.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/434347cf088fe3f6461781f186a3507006b62849/README.md) · [CDIG_full.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/434347cf088fe3f6461781f186a3507006b62849/src/CDIG_full.grc)


## 2026-12-03 · Remove the old flowgraph

Cleanup removes src/CDIG.grc. At this revision, the README and the original equalizer test still refer to that path.

Sources: [792f48d](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/792f48d024d09ba56b281f57b23c6fb416e06015)
