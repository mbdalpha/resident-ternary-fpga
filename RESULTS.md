# Experiment results

## Decoder replay

The 16-block RTL controller ran the math, science, and chat routes from the same checkpoint in three independent simulations. Each ready run generated four tokens. Across the three runs, 1,179,648 projection rows matched the software reference.

| Measurement | Result |
| --- | ---: |
| SRAM banks per route | 128 |
| Clocks to the first result | 14,743 |
| Clocks between steady outputs | 14,742 |
| Required clock for 15,000 tokens per second at that interval | 221.13 MHz |
| Projected steady rate at an assumed 250 MHz | 16,958 tokens per second |

The replay also checked output backpressure, a weight-load check on one bank, and token recovery after an injected fault. Each weight image was preloaded for the timing measurement. The clock rates are projections from simulation. Physical FPGA timing and measured board throughput are open.

After a change to how the decoder collects projection outputs, the rebuilt simulator reproduced all three route results, including the reference projection rows, generated tokens, and clock counts above. The component replay also passed all 20 cases across two layouts, including backpressure, invalid inputs, and recovery.

## SRAM images

Each route uses 18.75 MiB of weights. The verified image format separates 9.75 MiB of shared weights from 9 MiB of expert weights per route. Shared weights plus a route's expert image rebuilt every bank byte. Live route switching remains open.

## Model quality

Two checkpoints from a longer training run were evaluated on the same development items as the source checkpoint. Training token counts are cumulative.

| Measure | Source | 768 updates | 1,536 updates |
| --- | ---: | ---: | ---: |
| Target tokens during training | — | 415,745 | 835,734 |
| GSM8K exact marked answers, out of 32 | 1 | 0 | 0 |
| ARC-Easy correct answers, out of 570 | 144 | 145 | 144 |

At 768 updates the model chose C on 563 of 570 science questions. At 1,536 updates it chose A on 517. A fixed-letter baseline scored 158. All three conversation responses remained off task at both checkpoints. The source checkpoint remains the reference. The official test targets and comparable conversation quality are open.
