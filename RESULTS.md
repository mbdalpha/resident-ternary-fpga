# Experiment results

## Decoder replay

The 16-block RTL controller ran the math, science, and chat routes from the same checkpoint in three independent simulations. Each ready run generated four tokens. Across the three runs, 1,179,648 projection rows matched the software reference.

| Measurement | Result |
| --- | ---: |
| SRAM banks per route | 128 |
| Clocks to the first native controller result | 14,743 |
| Clocks between steady outputs | 14,742 |
| Required clock for 15,000 tokens per second at that interval | 221.13 MHz |
| Projected steady rate at an assumed 250 MHz | 16,958 tokens per second |

The replay also checked output backpressure, a weight-load check on one bank, and token recovery after an injected fault. Each weight image was preloaded for the timing measurement. The clock rates are projections from simulation. Physical FPGA timing and measured board throughput are open.

After a change to how the decoder collects projection outputs, the rebuilt simulator reproduced all three route results, including the reference projection rows, generated tokens, and clock counts above. The component replay also passed all 20 cases across two layouts, including backpressure, invalid inputs, and recovery.

The host stream replay passed on all three routes with one Verilator 5.054 build. Each route reproduced four reference token IDs in continuous generation, then repeated the sequence with forced prefill and a stalled response. Each replay preloaded the SRAM banks, restored two deliberately changed words through the stream, and loaded all 396 gain groups. The first stream result took 14,744 clocks. Steady results still took 14,742 clocks per token.

Verilator 5.020 diverged in both the native and stream replays. The passing results use Verilator 5.054. Loading every SRAM bank over the transport remains open.

A host timing harness checks every generated token against a reference and measures the time to receive the full output. It times prompt prefill separately. A stand-in exchange acknowledged the image load and returned the saved simulator trace for two four-token requests. The rehearsal used a one-token prompt. Physical throughput is still unmeasured.

## SRAM images

Each route uses 18.75 MiB of weights. The verified image format separates 9.75 MiB of shared weights from 9 MiB of expert weights per route. Shared weights plus a route's expert image rebuilt every bank byte. Live route switching remains open.

Storing all three routes in the current layout would take 1,280 UltraRAM blocks. A proposed layout packs adjacent lanes and stores the last depth tier partly in block RAM. Software reconstructed all three route images byte for byte. Separate Yosys tile mappings, scaled to the full layout, use all 960 UltraRAM blocks and 550 of 2,016 BRAM36 blocks on the VU47P. RTL simulation checked backpressure with synthetic inputs and recovered the original weight words at 13 sampled addresses in one two-lane tile and one three-lane tile, including each route start. The packed layout still needs a grouped loader, full-decoder integration, and physical timing. [AMD resource table](https://docs.amd.com/api/khub/documents/dGU6Y~1b8XPqDFk5ulti6g/content#page=17)

## Model quality

Four checkpoints from a longer training run were evaluated on the same development items as the source checkpoint. Training token counts are cumulative.

| Measure | Source | 768 updates | 1,536 updates | 3,072 updates | 3,456 updates |
| --- | ---: | ---: | ---: | ---: | ---: |
| Target tokens during training | — | 415,745 | 835,734 | 1,667,622 | 1,874,408 |
| GSM8K exact marked answers, out of 32 | 1 | 0 | 0 | 0 | 0 |
| ARC-Easy correct answers, out of 570 | 144 | 145 | 144 | 142 | 142 |

At 3,072 and 3,456 updates the model chose C on all 570 science questions. A fixed-letter baseline scored 158. The 3,456-update run hit the GSM8K generation cap on 3 of 32 questions, down from 7 at 3,072. All three conversation responses remained off task at every checkpoint. The source checkpoint remains the reference.

At 1,536 updates, running the same weights with the arithmetic used in training yielded the same accuracy totals as fixed-state evaluation. Two ARC-Easy choices changed, with one gain and one loss. All three conversation replies were identical. Both modes used ternary weights and 8-bit activations.

A paired run started both schedules from the 3,456-update checkpoint and trained each for 384 more updates. The alternate schedule brought previously unseen training documents forward in math and science. On a larger set of 128 GSM8K development questions, the original and alternate schedules scored 2 and 4 using exact marked answers. The alternate gained four correct answers and lost two (exact McNemar p = 0.6875). Repeating the most common answer scored 5. The 192-token cap stopped 4 replies in the original run and 19 in the alternate.

Both checkpoints scored 142 of 570 ARC-Easy development questions, picking C every time. Both scored 138 in the rotated order and kept the same answer across orders on zero questions. Manual review found that all three conversation replies in each run missed the requested follow-up. The original schedule remains the control after this single comparison.

The original schedule ran to 6,144 updates, adding 1,247,990 target tokens after update 3,840. Both checkpoints were scored on the same GPU with fixed-state arithmetic. Exact marked GSM8K answers went from 2 to 1 out of 128. The most common answer scored 5 when used as a fixed guess. ARC-Easy stayed at 142 of 570, with C highest on every question. Both checkpoints scored 138 in the rotated order and kept the same choice across orders on zero questions. Both missed all three conversation follow-ups in manual review. One of the 6,144-update replies hit the 96-token cap. The 6,144-update checkpoint did not advance.

The official test targets and comparable conversation quality are open.

## Pretrained model compression

A cold compression trial kept blocks 0, 9, 18, and 27 of Qwen3-0.6B and limited generation to 4,096 allowed token IDs. A separate arm used the same blocks with group-64 ternary weights. All arms ran in llama.cpp with greedy decoding. They scored the same development questions and three scripted two-turn checks. This comparison used a shared empty thinking prefix, including on the 4B Instruct model. Its prior official evaluation used a different prompt.

| Model and output head | GSM8K exact marked answers (24) | ARC-Easy (48) | Two-turn checks (3) |
| --- | ---: | ---: | ---: |
| 0.6B, full vocabulary | 6 | 23 | 2 |
| 0.6B, fixed shortlist | 0 | 23 | 0 |
| 0.6B, prompt-aware shortlist | 1 | 23 | 2 |
| Four blocks, Q8 weights and fixed shortlist | 0 | 14 | 0 |
| Four blocks, ternary weights and fixed shortlist | 0 | 12 | 0 |
| 4B reference, full vocabulary | 12 | 47 | 2 |
| 4B reference, fixed shortlist | 13 | 47 | 1 |
| 4B reference, prompt-aware shortlist | 15 | 47 | 2 |

The fixed shortlist came from training reply frequencies. The prompt-aware shortlist first included prompt tokens and single-token variants with or without a leading space. It filled the remaining slots from the same frequency ranking. On each intact model, both shortlists preserved every ARC-Easy prediction. The 4B prompt-aware head gained four marked GSM8K answers and lost one against the full head (exact McNemar p = 0.375). This follow-up reused the development questions. The 4B model remains a software reference.

A separate 12-case check asked the 4B model to copy a value or make a small inference across two turns. All three heads failed every case under the first prompt format. A diagnostic rerun clarified the acknowledgement and removed the thinking prefix. The full, fixed, and prompt-aware heads then scored 10, 7, and 9 of 12. On the six copying cases they scored 6, 3, and 6. This result covers those scripted interactions, with the prompt revised after the first run.

Both four-block arms hit the GSM8K token cap on 23 of 24 questions and missed all three chat checks. A fixed ARC-Easy letter scored 15. The four-block candidate did not advance.

The four-block plan requires 16 MiB for aligned ternary projection weights and assumes 4 MiB for an 8-bit attention cache at 512 tokens. The software runs kept the original tokenizer and complete input embedding lookup and applied the shortlist after computing logits. The design has no measured FPGA frequency or throughput.

## Following supplied evidence

The 3,072-update ternary student scored C highest among A–D on all 256 prompts in a SciQ validation probe. The probe used 32 screened questions and four answer orders per question. Each pair kept the question and answer order fixed and changed a sentence to stipulate a different answer. The student got both answers right in 0 of 128 pairs. The mean shift in the edited answer's score relative to the original answer was −0.00017 logits.

A follow-up scored the full answer text in one answer order per question. Raw, length-normalized, and calibrated scoring each got both answers right in 0 of 32 pairs. The scoring rules changed their selected answer on zero to two pairs when the evidence changed.

A matched training run gave the science experts 192 updates with relevant evidence. A control got the same questions, labels, and evidence sentences, with the sentences swapped between questions. On the 32 held-out SciQ questions, letter scoring got both variants right in 3 of 128 orders for the relevant-evidence arm and 2 of 128 for the control. Neither arm got both variants right in at least three orders for any question. The relevant-evidence arm fell short of the preset gate.

Moving the evidence closer to the answer left the paired scores low. The model got both variants right in 3 of 128 orders with evidence before the question, 5 after the question, and 1 after the choices. Moving the evidence also changed the position of other prompt text.

A second matched run trained the relevant-evidence arm with all 64 shared recurrent projections open for updates. Both runs started from the same checkpoint and used the same 768 answer targets. The table counts orders where the model got both evidence variants right.

| Parameters trained | 32 sampled training questions, out of 128 orders | 32 held-out questions, out of 128 orders |
| --- | ---: | ---: |
| Science experts | 2 | 3 |
| Science experts and shared recurrent projections | 1 | 0 |

Neither run got both variants right in three or more orders for any sampled training or held-out question after one pass.

Two matched runs then trained on both evidence variants of 12 questions. The second run added a loss term that rewards changes in answer scores when the evidence changes. After eight presentations per variant, both runs got 0 of 48 training orders right on both variants.

| Training questions | Presentations per variant | Both answers right on held-out orders, out of 128, with answer loss | Both answers right with added paired loss |
| ---: | ---: | ---: | ---: |
| 12 | 8 | 0 | 0 |
| 12 | 64 | 2 | 1 |
| 96 | 8 | 0 | 0 |

After 64 presentations, both runs got both variants right in all 48 training orders. The 96-question runs used the same 768 updates and 6,144 answer targets, with different prompts. They got both variants right in 2 and 32 of 128 sampled training orders, respectively. None of the runs got both variants right in at least three orders for any of the 32 held-out questions. This was one seed on the same held-out fixture throughout.

A matched schedule test trained on the same evidence variants, answer orders, and placements for 32 questions. One schedule alternated between shorter and longer evidence distances. The other trained on all shorter placements first, then all longer placements. Each used 768 updates and 6,144 answer targets. The table counts orders where the model scored both correct answer letters highest.

| Questions and evidence placement | Mixed order, out of 128 | Shorter placements first, out of 128 |
| --- | ---: | ---: |
| Training, original placement | 106 | 116 |
| Training, shorter distance | 104 | 51 |
| Held-out, original placement | 6 | 0 |
| Held-out, shorter distance | 6 | 3 |

At the original placement, the mixed and shorter-first schedules got both variants right in at least three orders on one and zero held-out questions, respectively. The shorter-first schedule needed at least eight and missed the preset gate. This was one seed on the same 32-question held-out fixture. No official benchmark scores were collected for these checkpoints.

## Causal lookup prototype

A standalone RTL module retrieves a value from the last 192 committed tokens. It scores signed 32-channel query and key vectors with an integer dot product. The oldest entry wins a tie. A caller can veto a result and leave the stored history intact.

The 192-token configuration matched a separate integer reference across 421 requests, including 39 vetoes and 141 stalled responses. Directed tests also covered a reset during the scan. A full window returned its result 200 simulated clocks after accepting the request. Separate Yosys mapping used 15 BRAM36 and 32 DSP48E2 for the lookup. The adapter's input and output projections, full-decoder timing, and physical board throughput are open.

A matched quality probe compared the lookup adapter with a 32-channel leaky state. Each arm started with the same frozen ternary model and trained only the adapter for 768 updates and 6,144 answer targets. The lookup could store 24 KiB of token data. The leaky state stored 96 bytes. Both arms scored four answer letters from the existing vocabulary head.

| Questions | Leaky state | Token lookup |
| --- | ---: | ---: |
| Training, both variants correct out of 384 answer orders | 8 | 8 |
| Held-out, both variants correct out of 128 answer orders | 1 | 3 |
| Held-out questions with both variants correct in at least three orders | 0 | 0 |

The gate required at least eight qualifying held-out questions and passing paired and directional tests. Both adapters also fit few training orders. The longest prompt had 168 tokens, within the 192-token window. The result covers this adapter, budget, seed, and reused development fixture. The lookup remains a standalone prototype.

## Teacher replies

A local Qwen teacher produced 32 usable pairs from 64 screened training questions. Each pair kept the same question and used either the human solution or the teacher solution. Teacher replies had to match the human final answer and fit the student context.

In an eight-update smoke run, the human-reply arm answered 0 of 32 GSM8K development questions correctly and the teacher-reply arm answered 1. Both started from the same checkpoint and changed only the math experts. The sample is too small to establish an accuracy gain.

Replaying the cached teacher replies with a narrow formatting repair recovered 18 more pairs. The repair adds the answer marker when a worked reply ends with a standalone number. Each repaired reply still had to pass the answer, context and overlap checks.

A second random sample produced 221 usable pairs from 288 training questions. Of the accepted replies, 109 (49%) used the answer-marker repair.

Both arms trained for 48 updates on the same 192 prompts. The human-reply arm answered 4 of 128 GSM8K development questions correctly and the teacher-reply arm answered 3. Both scores use exact marked answers. A fixed guess using the most common correct answer scored 5. Against the human arm, the teacher arm gained one correct answer and lost two (exact McNemar p = 1.0). The 192-token generation cap stopped 4 human-arm replies and 11 teacher-arm replies. The arms used 15,518 and 10,601 supervised tokens, respectively. Neither checkpoint advanced.

## GPU training

On an H100, a fused fixed-point recurrence matched the reference logits and all 48 checked gradient matrices on one four-example batch with a maximum context of 133 tokens. Across five alternating measurements per implementation, median forward and backward time was 139 ms with the reference and 80 ms with the fused recurrence.

A separate 96-update replay of the answer-loss run produced bit-identical weights and optimizer state with both implementations. The timing measures GPU training on the sampled batch. FPGA inference timing is measured separately.
