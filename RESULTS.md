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

## SRAM images

Each route uses 18.75 MiB of weights. The verified image format separates 9.75 MiB of shared weights from 9 MiB of expert weights per route. Shared weights plus a route's expert image rebuilt every bank byte. Live route switching remains open.

## Model quality

The first milestone of a longer training run covered 415,745 target tokens in complete documents. The paired development evaluation used the same items for the source and trained checkpoints.

| Development measure | Source | Trained |
| --- | ---: | ---: |
| GSM8K exact marked answers, out of 32 | 1 | 0 |
| ARC-Easy correct answers, out of 570 | 144 | 145 |

The science run picked C on 563 questions. A fixed-letter baseline scored 158. All three conversation prompts remained off task. The source checkpoint remains the reference. The official test targets and comparable conversation quality are open.
