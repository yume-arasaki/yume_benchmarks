# LingSante 3.1 Flash on one DGX Spark with MTP

[Watch the 18-second Agent Grid video](../assets/2026-12-02-lingsante31-agent-grid/mtp-full-grid/lingsante-mtp.mp4)

If you're running Cruz's LingSante pack locally, MTP changed the pace: our near-35k OMP-shaped turn went from 16.23 to 23.18 tok/s; Hermes-shaped, 16.03 to 21.72. Engine-reported generation, on one GB10.

This Yume run covered 44 cells / 291 MTP-on requests, each matched to a saved MTP-off baseline. It is a sequential saved-baseline comparison, not a controlled randomized causal experiment. Output lengths differ, so read the rates as a practical signal.

The short JSON repeats moved from roughly 16.6-16.7 to 24.6-25.6 tok/s. The more useful result for long work is the after-fill generation ladder, MTP-off -> on, in TG tok/s: 8,086 prompt tokens 16.44 -> 21.91, 32,185 tokens 16.1 -> 20.0, 128,473 tokens 14.69 -> 18.38, 256,961 tokens 13.18 -> 15.18. The gain narrows at the far end, which is the honest shape.

OMP-shaped near 35k: 16.23 -> 23.18 tok/s. Hermes-shaped near 35k: 16.03 -> 21.72 tok/s; its response was a tool handoff, not an executed search. These are single shaped turns, not full official clients.

At near 35k, the OMP-shaped turn generated 2,048 tokens; Hermes generated 64 versus 65. That difference in output length is why I am not summing these into a single headline or global peak.

Cruz's pack is LingSante-3.1-Flash-REXL3-SAGE-1.51bpw on ExllamaV3/TabbyAPI forks, one GB10, TP1, Q4 KV cache, batch 1, thinking off; MTP was enabled in our local serving configuration. All rates are engine-reported. These measurements describe generation speed in this setup; they do not establish quality or end-to-end application performance.

## Three hook options

1. If you're running Cruz's LingSante pack locally, MTP changed the pace: our near-35k OMP-shaped turn went from 16.23 to 23.18 tok/s; Hermes-shaped, 16.03 to 21.72. Engine-reported generation, on one GB10.

2. Cruz's LingSante pack got faster with MTP enabled locally. But how much survives a long prompt? At the largest after-fill point, generation moved from 13.18 to 15.18 tok/s; near 35k, our OMP-shaped turn moved from 16.23 to 23.18.

3. Before you judge Cruz's LingSante pack by its short JSON speed, look at the filled-context runs: 16.44 to 21.91 tok/s near 8k, and 13.18 to 15.18 near 257k. MTP helped generation in these saved-baseline measurements on one GB10.

## Code and JSON speed

Engine-reported generation in tok/s, median of three C1 requests per workload and setting.

| Short C1 workload | MTP off | MTP on |
|---|---:|---:|
| Code | 16.60 | 25.53 |
| JSON | 16.67 | 24.58 |

## Recipe and sources

Source: report destination https://github.com/yume-arasaki/yume_benchmarks/blob/main/reports/2026-12-02-lingsante31-agent-grid.md ; pack pin https://huggingface.co/vcruz305/LingSante-3.1-Flash-REXL3-SAGE-1.51bpw/tree/4b18ced32ba3de0194acb0f26b82b96f82f34030 ; engine fork pin https://github.com/vcruz305/exllamav3/tree/c702887ba7be368e1714339dd755a7c3c9b263d5 ; server fork pin https://github.com/vcruz305/tabbyAPI/tree/a2898191eed710b55066d699ce829a976b4b3272

## Full grid

The table gives engine-reported rates in tokens per second. Each concurrent cell shows the median request rate across its participants. A dash means at least one participant lacks a positive reported rate. Request counts and output lengths are in the [grid evidence](../data/2026-12-02-lingsante31-agent-grid/mtp-full-grid/grid-evidence.json).

| Cell | Requests | Prefill off | Prefill on | Generation off | Generation on |
|---|---:|---:|---:|---:|---:|
| job/structured/c1/r1 | 1 | 116.33 | 59.38 | 16.71 | 25.67 |
| job/structured/c1/r2 | 1 | 120.00 | 117.65 | 16.63 | 25.79 |
| job/structured/c1/r3 | 1 | 120.00 | 117.65 | 16.60 | 25.78 |
| job/prose/c1/r1 | 1 | 125.00 | 95.59 | 16.71 | 23.79 |
| job/prose/c1/r2 | 1 | 120.75 | 118.52 | 16.71 | 23.92 |
| job/prose/c1/r3 | 1 | 125.00 | 122.64 | 16.70 | 23.74 |
| job/code/c1/r1 | 1 | 137.14 | 131.51 | 16.61 | 25.55 |
| job/code/c1/r2 | 1 | 135.71 | 133.80 | 16.59 | 25.53 |
| job/code/c1/r3 | 1 | 135.71 | 131.94 | 16.60 | 25.43 |
| job/json/c1/r1 | 1 | 125.40 | 123.44 | 16.67 | 24.58 |
| job/json/c1/r2 | 1 | 125.40 | 123.44 | 16.57 | 25.59 |
| job/json/c1/r3 | 1 | 125.40 | 123.44 | 16.70 | 24.56 |
| job/maths/c1/r1 | 1 | 100.00 | 95.45 | 16.56 | 21.06 |
| job/maths/c1/r2 | 1 | 100.00 | 95.45 | 16.54 | 21.20 |
| job/maths/c1/r3 | 1 | 100.00 | 95.45 | 16.71 | 20.75 |
| job/tools/c1/r1 | 1 | 165.54 | 166.67 | 16.53 | 23.89 |
| job/tools/c1/r2 | 1 | 199.19 | 199.19 | 16.43 | 23.80 |
| job/tools/c1/r3 | 1 | 200.00 | 200.00 | 16.43 | 24.05 |
| depth/retrieve/8192 | 1 | 235.18 | 234.37 | 16.51 | 25.49 |
| depth/decode-after-fill/8192 | 1 | 236.50 | 236.09 | 16.44 | 21.91 |
| depth/retrieve/32768 | 1 | 230.61 | 228.34 | 15.99 | 23.95 |
| depth/decode-after-fill/32768 | 1 | 231.56 | 230.47 | 16.10 | 20.00 |
| depth/retrieve/131072 | 1 | 195.10 | 190.06 | 14.64 | 21.07 |
| depth/decode-after-fill/131072 | 1 | 196.32 | 191.88 | 14.69 | 18.38 |
| depth/retrieve/262144 | 1 | 160.46 | 154.58 | 13.08 | 17.19 |
| depth/decode-after-fill/262144 | 1 | 160.51 | 154.20 | 13.18 | 15.18 |
| depth/job/structured/32768 | 1 | 231.78 | 230.84 | 16.06 | 24.21 |
| depth/job/prose/32768 | 1 | 231.78 | 231.08 | 16.14 | 23.24 |
| depth/job/code/32768 | 1 | 231.82 | 230.95 | 16.04 | 24.08 |
| depth/job/tools/32768 | 1 | 231.09 | 230.50 | 15.85 | 22.56 |
| depth/job/structured/131072 | 1 | 196.09 | 192.76 | 14.63 | 20.99 |
| depth/job/prose/131072 | 1 | 196.10 | 192.28 | 14.71 | 19.48 |
| depth/job/code/131072 | 1 | 196.18 | 191.19 | 14.62 | 20.90 |
| depth/job/tools/131072 | 1 | 194.97 | 189.70 | 14.56 | 19.61 |
| client/omp-shaped-http/35000 | 1 | 231.36 | 229.40 | 16.23 | 23.18 |
| client/hermes-shaped-http/35000 | 1 | 229.31 | 227.81 | 16.03 | 21.72 |
| concurrency/prose/c1 | 1 | 115.69 | 113.46 | 16.60 | 22.97 |
| concurrency/prose/c2 | 2 | 115.69 | 114.57 | 16.61 | 23.55 |
| concurrency/prose/c4 | 4 | 115.69 | 114.57 | 16.61 | 23.12 |
| concurrency/prose/c8 | 8 | 114.84 | 113.73 | 16.60 | 23.15 |
| concurrency/prose/c16 | 16 | 115.69 | 113.46 | 16.60 | 23.38 |
| concurrency/prose/c32 | 32 | 115.69 | 113.46 | 16.60 | 23.26 |
| concurrency/prose/c64 | 64 | 115.69 | 113.46 | 16.61 | 23.23 |
| concurrency/prose/c128 | 128 | 115.69 | 113.46 | 16.60 | 23.31 |

[Technical review](../data/2026-12-02-lingsante31-agent-grid/mtp-full-grid/technical-dd.json) · [Hamster draft audit](../data/2026-12-02-lingsante31-agent-grid/mtp-full-grid/hamster-audit.json) · [Earlier MTP-off report](https://github.com/yume-arasaki/yume_benchmarks/blob/78761ca3c7206145df00bc2f39b53d9c84aa1298/reports/2026-12-02-lingsante31-agent-grid.md)
