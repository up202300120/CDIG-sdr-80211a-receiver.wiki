# Known-Frame Loss Monitor

The custom block counts how many test frames the receiver misses.

1. The synthetic source gives each frame an ID and tells the monitor which IDs to expect.
2. The receiver decodes the signal and sends the recovered IDs to the monitor.
3. The monitor compares the two lists and reports **expected**, **matched**, and **missing** frames. It also counts repeat IDs separately.

**Example.** In the burst-loss test, we removed four of 32 synthetic frames. The monitor reported 28 matched and four missing, for a loss rate of 12.5%.

To try it in Companion, set `source_mode` to `synthetic` and `synthetic_frames` to `32`. With the default settings, the final console summary should show 32 matched and zero missing. The loss calculation needs a list of expected IDs, which the synthetic source supplies.
