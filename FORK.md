# PCSX2 Performance Fork

This fork focuses on making PS1 and PS2 games better to play. Optional settings can trade hardware timing accuracy for shorter loads and more headroom in demanding scenes.

## Changes

- Performance and settings. Higher Emotion Engine clocks up to 600%, faster virtual disc reads and seeks including experimental uncapped mode, and Vulkan changes that reduce synchronization in eligible draws.
- Correctness. Fixes for signed EE division, x86 memory operand encoding, GPU readback synchronization, and DMA transfers at memory boundaries.
- Maintenance. Static-analysis fixes for integer widths, enum conversions, control flow and includes across the emulator.

## Measurements

On an RTX 4070 Laptop GPU, two runs per configuration replayed a dense Dynasty Warriors 4 fight at 4x Vulkan with repeated circular attacks and the same starting checkpoint. With a 2x draw-distance patch used in both configurations, the optional raster-ordered alpha path reduced measured GPU time from about 19-20 ms to 5.4-5.5 ms per frame. The two optimized runs reached full emulation speed.

In Summoner, two runs per configuration timed travel from accepting the world-map prompt to the first visible frame in Lenele. At 4x Vulkan and 600% EE, stock disc scheduling took 12.37-12.64 s and 32x took 2.74-2.98 s. A single 128x run took 2.77-3.00 s. These are measurements of those scenes on development builds. The Lenele timings end at the first city frame, with input response measured separately.

## Source and builds

The upstream base is PCSX2 commit a81f1aa39. Copyright and license notices are retained. See [COPYING.GPLv3](COPYING.GPLv3) and the notices in the source tree.

See the [PCSX2 build guide](https://pcsx2.net/docs/advanced/building/) for dependencies and build instructions. Bring your own BIOS and games.
