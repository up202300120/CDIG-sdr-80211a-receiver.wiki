# 23–29 November · Synchronization and equalization


## 2026-11-23 · Top-level receiver flowgraph

A new top-level Companion flowgraph was uploaded. The subsequent block guides document the short- and long-training synchronization stages.

Sources: [c07b2c0](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/c07b2c06a4fdb277ef0ed89e628351a3ee9156c1) · [CDIG.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/c07b2c06a4fdb277ef0ed89e628351a3ee9156c1/CDIG.grc)


## 2026-11-23 · Synchronization block guides

The Sync Short guide explains SEARCH, DETECT and COPY, including the coarse CFO correction and the prototype tag placement. The Sync Long guide explains matched filtering, training-peak pairing, fine CFO, the delayed input and output formatting.

Sources: [82c24d3](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/82c24d3e54b076572a6015c9f1ad52a01649f08f) · [sync_short_block_guide.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/82c24d3e54b076572a6015c9f1ad52a01649f08f/sync_short_block_guide.pdf) · [sync_long_explained.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/82c24d3e54b076572a6015c9f1ad52a01649f08f/sync_long_explained.pdf)


## 2026-11-29 · Documentation cleanup

The repository removed the top-level Week 1–3 PDF copies. The original documents remain available through their pinned upload commits on the weekly pages.

Sources: [3e3aabd](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/3e3aabdc91dd0a4445b15ef84d6aa493cc86c39c)


## 2026-11-29 · Receiver and documentation folders

The main flowgraph and synchronization PDFs moved into the src directory. The superseded CDIGPROJ.grc was removed.

Sources: [202b6f3](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/202b6f3301b51108f353f245e1ab7fdcf4d1686a) · [CDIG.grc](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/202b6f3301b51108f353f245e1ab7fdcf4d1686a/src/CDIG.grc)


## 2026-11-29 · Document the receiver architecture

The updated README records the flowgraph and prototype interfaces. The Sync Long guide covers the matched-filter search, peak pairing, fine CFO and cyclic-prefix removal. The README still lists FFT vector-length correction, equalization and decoding as unfinished.

Sources: [07d50ea](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/07d50ea9bc7d1db2a382bd2aae0e07c0a1952501) · [README.md](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/07d50ea9bc7d1db2a382bd2aae0e07c0a1952501/README.md) · [BASE WEEK1.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/07d50ea9bc7d1db2a382bd2aae0e07c0a1952501/doc/BASE%20WEEK1.pdf) · [OFDM Sync Long Code and Theory Guide.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/07d50ea9bc7d1db2a382bd2aae0e07c0a1952501/doc/OFDM%20Sync%20Long%20Code%20and%20Theory%20Guide.pdf) · [sync_short_block_guide.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/07d50ea9bc7d1db2a382bd2aae0e07c0a1952501/doc/sync_short_block_guide.pdf)


## 2026-11-29 · Equalization theory and implementation guide

The equalizer guide documents the two-LTF channel estimate, zero-forcing correction, four-pilot phase tracking and the 48-data-bin output. The diff adds the PDF.

Sources: [4306388](https://github.com/up202300120/CDIG-sdr-80211a-receiver/commit/43063883641300465c5388ad6a9725f8bff260de) · [OFDM Equalize Symbols Code and Theory Guide.pdf](https://github.com/up202300120/CDIG-sdr-80211a-receiver/blob/43063883641300465c5388ad6a9725f8bff260de/doc/OFDM%20Equalize%20Symbols%20Code%20and%20Theory%20Guide.pdf)
