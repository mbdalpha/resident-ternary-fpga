# Resident ternary decoder on FPGA

This project explores single-stream language-model decoding on one FPGA. The target is 15,000 generated tokens per second at batch size one with the active ternary weights in on-chip SRAM.

The quality targets are at least 1,000 correct answers on the official GSM8K test, at least 2,000 on the official ARC-Easy test, and comparable multi-turn conversation quality.

[Read the experiment results](RESULTS.md).

## Milestones

- [x] Run a complete autoregressive decode loop in RTL simulation.
- [x] Replay the math, science, and chat routes with the same controller.
- [x] Verify that the shared weights and each route's expert weights reconstruct its SRAM image.
- [ ] Place and route the complete design for a target FPGA.
- [ ] Measure single-stream generation throughput on the board.
- [ ] Meet the math, science, and conversation quality targets.

This repository tracks public milestones, aggregate measurements, and experiment outcomes.
