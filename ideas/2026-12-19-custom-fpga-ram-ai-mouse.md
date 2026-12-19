# Custom FPGA-Embedded RAM + AI-Trained Humanized Mouse Input

- **Date:** 2026-12-19
- **Tags:** `#hardware` `#fpga` `#ai` `#anti-cheat`
- **Effort Estimate:** Pipe Dream (Hardware) / Month (AI Input Model)

## The Pitch
If modern kernel anti-cheats lock down software memory reads and detect PCIe DMA cards, bypass the OS completely by building custom RAM sticks with embedded FPGAs that snoop, share, and process memory traffic directly on the bus. Pair that hardware-level state extraction with a generative AI model trained on a massive dataset of real human mouse telemetry to produce undetectable, human-like aim movements.

## The Problem / Spark
Triggered by watching [We already detected your 2PC cheat setups.](https://www.youtube.com/watch?v=1iBMNN23zrc). Kernel-level anti-cheats have effectively killed internal software cheats, and standard 2PC vision setups (HDMI capture + YOLO) are limited to 2D screen data while still getting caught on USB microcontroller probing. The spark: if software can't watch RAM anymore, just build our own RAM that watches itself—and solve the input side with a large-scale AI humanization model (the AI input part is something I might actually explore in the future).

## Rough Architecture / How It Might Work
- **Custom FPGA DIMMs (Memory Extraction):**
  - Design custom dual-channel RAM sticks integrating onboard FPGA chips alongside the DRAM modules.
  - The FPGAs passively tap or intercept the memory bus, communicate with each other to reassemble interleaved dual-channel data, and filter/process target game state (player coordinates, health, map geometry) directly in hardware.
  - Stream only the lightweight, filtered game-state diffs out over a high-speed external link (e.g., Thunderbolt 4 / USB4) to a secondary processing node.
- **Large-Scale AI Mouse Humanization (Input Synthesis):**
  - Collect or source a large dataset of raw, high-polling-rate (1000Hz+) human mouse telemetry across diverse mice, mousepads, grips, sensitivities, and in-game scenarios.
  - Train a generative sequence model to output realistic integer `(dx, dy)` USB HID packets—capturing natural flick acceleration, micro-corrections, overshoot, hesitation, and sensor noise rather than hardcoded Bezier curves.
  - Inject the merged movement stream back into the main PC via a low-latency wire-level hardware bridge (ideally an FPGA passthrough so the real mouse answers USB probes directly).

## Obvious Catch / Why I'm Not Building It
- **DDR4/DDR5 Signal Integrity & Physics:** Multi-GHz DDR traces cannot be passively split without causing reflections that break memory training; acting as an active DDR slave PHY in FPGA fabric is a multi-year ASIC/FPGA team R&D project (commercial interposers cost $50k–$150k+).
- **Bandwidth, Power & Space:** Dual-channel DDR4/DDR5 (~50–96 GB/s) massively exceeds Thunderbolt 4 (~4 GB/s data), and two GHz-class FPGAs + controllers would pull 20–40W+ per stick, exceeding DIMM slot power and clearance limits.
- **Architectural Counters:** Passive RAM snooping misses hot data sitting in CPU L1/L2/L3 caches, and hardware memory encryption (Intel TME / AMD TSME) turns everything on the DDR bus into unreadable ciphertext.
- **Why only the AI part might happen:** Building custom DDR5 FPGA sticks is way out of reach for a solo project, whereas training a human-like mouse trajectory/packet model on a large dataset is actually doable as a standalone ML project later.
