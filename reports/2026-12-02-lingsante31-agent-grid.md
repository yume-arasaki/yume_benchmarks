# LingSante 3.1 Flash Agent Bench Grid: speed presentation

This benchmark presents C1 baseline speed, throughput after context fill, and OMP-/Hermes-shaped model turns near 35k pre-turn. Correctness and completed applications are separate observations; they are not required to report a valid timing measurement. This revision reuses the saved 44-cell / 291-observation campaign and performs no new inference.

## Reviewed post

If you're planning a local coding session, here's Cruz's LingSante pack on one GB10: 16.70 tok/s on a short JSON run, with 16.23 and 16.03 tok/s on two near-35k client-shaped turns. All engine-reported.

Setup
LingSante-3.1-Flash-REXL3-SAGE-1.51bpw from Cruz's pack, with ExllamaV3/TabbyAPI forks, integrated locally on one GB10, TP1, Q4 KV cache, batch size 1, thinking off, 262144 context. All rates are engine-reported PP and TG from captured TabbyAPI usage, separate from independent wire decode or whole-app wall timing.

Short JSON, C1, no added history: 79 actual prompt tokens, 0 cached, 47 generated. PP 125.40 tok/s; TG 16.70 tok/s. That is the highest TG among three JSON repeats, the others at 16.67 and 16.57. That is a 47-token sample, not a theoretical speed ceiling.

After-fill depth ladder, paired engine-reported PP/TG (tok/s) from the same RoCE facts requests, 256 output tokens each and 0 cached:
8,086 prompt tokens: PP 236.50 / TG 16.44
32,185: PP 231.56 / TG 16.10
128,473: PP 196.32 / TG 14.69
256,961: PP 160.51 / TG 13.18
JSON and depth are different protocols; the depth table stands on its own.

Client-shaped first turns near 35k, engine-reported PP/TG (tok/s):
OMP-shaped: 34,750 prompt, 2,048 completion, PP 231.36 / TG 16.23.
Hermes-shaped: 36,033 prompt, 64 completion, PP 229.31 / TG 16.03.
These are OMP-/Hermes-shaped single model turns, distinct from full official clients or whole app timing. The output lengths differ explicitly. The 64-token Hermes response was a tool handoff.

These are saved per-turn measurements. Task correctness and completion are separate checks; this presentation adds no new experiments.

Across the after-fill ladder, generation ranged from 16.44 to 13.18 tok/s while input processing ranged from 236.50 to 160.51 tok/s. The near-35k client turns reported about 16 tok/s generation under the same clock family.

Post SHA-256: `8fc0edb97c648d16426a3e855f6401cd04f5b084c3c58f2995fb3846a7afc136`. Fresh technical DD and Hamster audit bind this exact text.

## Single-scene speed video

[18-second MP4](../assets/2026-12-02-lingsante31-agent-grid/speed-display-revision/lingsante-speed-grid.mp4)

![Speed dashboard](../assets/2026-12-02-lingsante31-agent-grid/speed-display-revision/speed-dashboard.png)

## Three hook options

1. If you're planning a local coding session, here's Cruz's LingSante pack on one GB10: 16.70 tok/s on a short JSON run, with 16.23 and 16.03 tok/s on two near-35k client-shaped turns. All engine-reported.

2. If you're sizing a long-context run, Cruz's LingSante pack reported 13.18 tok/s generation at 256,961 prompt tokens on one GB10. The matching input-processing rate was 160.51 tok/s. Here's the speed map.

3. Before you load a huge prompt, check the input-processing rate too. Cruz's LingSante pack reported 236.50 tok/s at 8,086 prompt tokens and 160.51 at 256,961; generation was 16.44 and 13.18 tok/s.

## Recipe and source reply

Pack: https://huggingface.co/vcruz305/LingSante-3.1-Flash-REXL3-SAGE-1.51bpw (SHA 4b18ced32ba3de0194acb0f26b82b96f82f34030). Engine fork: https://github.com/vcruz305/exllamav3 (SHA c702887ba7be368e1714339dd755a7c3c9b263d5). Server fork: https://github.com/vcruz305/tabbyAPI (SHA a2898191eed710b55066d699ce829a976b4b3272). Local integration recipe SHA-256 7a827bd1e18ed7988b02b11f2339443a74a81991a337dc9cfb846d27b335da37; config SHA-256 b71bdefe56119cf99f64d0883c69e9f3afbb63d75f791ef70122a2da64f1cf95. Report: https://github.com/yume-arasaki/yume_benchmarks/blob/main/reports/2026-12-02-lingsante31-agent-grid.md

## C1 JSON baseline

Zero **added history**, not zero input tokens. The JSON request has 79 prompt tokens; the selected third repeat generated 47 tokens. Its engine-reported generation rate is **16.70 tok/s**, the highest of three repeats (16.67, 16.57, 16.70). This is a short measured reference, not a theoretical global peak. The JSON request is distinct from the integer-count protocol previously called structured.

| Actual prompt tokens | PP tok/s | TG tok/s | Generated tokens |
| --- | --- | --- | --- |
| 79 | 125.4 | 16.7 | 47 |

## Depth: matched prefill and generation

Each row is one after-fill request with 256 generated tokens and zero reported cached tokens. PP and TG are paired from that same captured response.

| Actual prompt tokens | PP tok/s | TG tok/s | Generated tokens |
| --- | --- | --- | --- |
| 8086 | 236.5 | 16.44 | 256 |
| 32185 | 231.56 | 16.1 | 256 |
| 128473 | 196.32 | 14.69 | 256 |
| 256961 | 160.51 | 13.18 | 256 |

## Client-shaped turns near 35k

OMP and Hermes names identify realistic history/tool prompt shapes, not execution of the complete official clients. These are the canonical V1 single model turns. Both use a 2,048-token cap; their actual generated lengths differ. No working-app or tool-execution claim follows from the speed.

| Actual prompt tokens | PP tok/s | TG tok/s | Generated tokens |
| --- | --- | --- | --- |
| 34750 | 231.36 | 16.23 | 2048 |
| 36033 | 229.31 | 16.03 | 64 |

## Timing definitions

The main panels consistently use captured TabbyAPI engine counters: PP = `usage.prompt_tokens_per_sec`; TG = `usage.completion_tokens_per_sec`. They are active backend phase rates. Provider phase times and rates are rounded separately. They are not whole-app tokens divided by run wall time, nor a claim about the rate at which buffered output arrives on the socket.

Independent wire clocks remain in the source receipts. The two concurrency rail cells explicitly use independent aggregate wire generation windows: C1 prose 16.66 tok/s; C128 prose 16.37 tok/s. C128 is aggregate throughput, not per-user speed. The primary JSON and depth workloads differ, so they are not a controlled percentage comparison.

## Matched sensor window

The JSON R3 sensor envelope is 235.60895828326233 J over 47 generated tokens, **5.01 J/tok**, from four samples. It includes prefill and sampler overhead; it is not pure decode energy or wall energy. The former 3.89 J/tok belonged to an integer-count request and is not relabelled JSON. GPU-memory sampling is unavailable; no peak capacity estimate is inferred.

## Verification and provenance

The new scene is one persistent 18-second composition, 1920×1080, H.264, 30 fps, 540 frames. Runtime/layout/motion/contrast checks report zero errors. All 32 numeric readouts were checked at intermediate and final values, all 15 panels reveal from hidden, and the four bars land with their paired counters. Seeking 17→3→17 produced identical pixels; the largest unanimated interval is the one-second reading hold. The actual encoded frames were inspected.

[Speed receipts](../data/2026-12-02-lingsante31-agent-grid/speed-display-revision/speed-receipts.json) · [Exact post](../data/2026-12-02-lingsante31-agent-grid/speed-display-revision/post.txt) · [Source reply](../data/2026-12-02-lingsante31-agent-grid/speed-display-revision/sources-reply.txt) · [Technical DD](../data/2026-12-02-lingsante31-agent-grid/speed-display-revision/technical-dd.json) · [Hamster audit](../data/2026-12-02-lingsante31-agent-grid/speed-display-revision/hamster-audit.json) · [Video verification](../data/2026-12-02-lingsante31-agent-grid/speed-display-revision/video-verification.json). Portable records retain hashes while omitting private paths.

## Separate diagnostic history

The earlier multi-turn app-completion extension and its measured outcomes remain preserved at [the prior immutable report](https://github.com/yume-arasaki/yume_benchmarks/blob/c7224bde841064a5510eb174ed9fd9beafb1f6b9/reports/2026-12-02-lingsante31-agent-grid.md). Those outcomes are not eligibility criteria or speed figures for the client cards here. The original campaign is preserved at [its original report](https://github.com/yume-arasaki/yume_benchmarks/blob/8c919bd60b16e8a177f87030e210b000c22cbf9e/reports/2026-12-02-lingsante31-agent-grid.md). No social publication or canonical election is performed.
