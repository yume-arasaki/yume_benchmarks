# DeepSeek-V4.1-Flash-1214 on two DGX Sparks — new release, 1M window, 2M shared KV pool (2026-12-16)

2026-12-16 · [@yume_arasaki](https://x.com/yume_arasaki)

DeepSeek's 1214 checkpoint landed with a new EXL3 pack on Mia's TensorFold recipe. I swapped
the 1017 lane on the pair for it, ran the house Yume_Arasaki agent grid, and tested the new
1M-window configuration up to an 882k-token prompt.

**Strain:** `dsv41-1214-flash-exl3/tensorfold-tp2/mia/f0e2a37`
**Recipe:** [MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks) `@f0e2a37` (tag `v1214`; the old 1017 repo was renamed, with tag `v1017` preserving the old pin)
**Checkpoint:** `Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw` — EXL3 v1.7.1 `mul1`, 2.92 bpw, 41 shards, 212.95 GB
**Engram:** `deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `1589ebaad349c28fa53ee02584ff0b48c1728522`, shards 47/48 (101.54 GB each), packed per rank (95 GiB each)
**Engine:** ashhart/TensorFold `83b5b7f18657` + patches `0001`–`0074`, Zig 0.17.0; image `tensorfold-dsv41:dsv41-mul1-tp2-c2340e605303` (built locally)
**Serve:** spark-1 **:8007**, TP=2 over RoCE, served id `DeepSeek-V4.1-Flash-1214`, `max_batch_size` 4, thinking off for all grid cells, T=0, top_p=1, unique salt per prompt

## Headline

| | |
|---|---|
| Structured count-200 | **142.3 tok/s** C1 · **237.2** C2 · **289.8** C4 |
| Prose-600 / code-clamp / JSON | **72.0** / **129.4** / **84.2** tok/s C1 |
| Concurrency sweep | C1 **71.49** · C2 **104.54** · C4 **144.68** aggregate; 4-slot ceiling (`max_batch_size` 4), C8 queued-not-running recorded |
| Depth ladder | needle **18/18** across 8k → 900k targets; actual prompts 8,056 → **882,024** tokens |
| Prefill | **2,653 tok/s** at 8k → **1,521 tok/s** at 882k; TTFT 3.04 s → 579.91 s |
| Decode at depth | **59.8 → 58.1 tok/s** across 8k → 882k (`ctx-decode-256-v1`, flat) |
| Job at depth | 32k / 128k / 256k: structured **135.8 / 132.6 / 125.6**, prose **68.6 / 66.6 / 65.5**, code **127.4 / 114.4 / 118.8** |
| 35k towers | OMP **52.2** (39-token `bash` call, wall companion; stream all-delta 147.2) · Hermes **84.9** (130-token `web_search` ×3) |
| Quality | garble **0** in all cells; native `tool_calls` with zero XML; maths `exact_match=0` flagged tiny-sample |
| Load | 564.5 s to ready; **4.4 GiB** head / **6.1 GiB** worker available after load |

## The new release

The 1214 recipe is a broad engine upgrade on the same two-Spark topology: upstream TensorFold
`83b5b7f1` with 74 patches, a **2,097,152-token shared FP8 MLA KV pool** (`KV_SPLIT=0`) with a
1,048,576-token native window per stream and `PARALLEL=4`, FP8 dense prefill, DSpark drafts on
(`DSPARK_WIDTH=5`, `DSPARK_NARROW=3`, `MARKOV_FP8=1`), copy drafting and OpenAI `prediction`
support, and a GPU vision sidecar (up to 50 images, `video_url`).

Preflight on the live lane: `/health` returned `status=ok`, `max_batch_size=4`, v1.4.2;
`/v1/models` returned `DeepSeek-V4.1-Flash-1214` with `max_model_len=1048576` and `vision=true`;
exact echo passed; streaming native `tool_calls` returned `get_weather` with `{"city":"Tokyo"}`
and no XML; `/v1/tokenize` worked. Thinking off was verified with both
`chat_template_kwargs.enable_thinking=false` and `reasoning_effort=none` (0 reasoning tokens);
thinking-on streams `delta.reasoning_content` and the harness parses both `delta.reasoning` and
`delta.reasoning_content`.

Mia's README reports 64.5 tok/s prose C=1 with thinking on at temp 0.7 and 55.9 tok/s through
`tools/bench.py` at T=0. My house grid is a different clock (thinking off, T=0, top_p=1) and
lands at **72.0 tok/s** prose C1, with structured/code higher under drafting.

## Night 1 + 1b — empty KV, raw HTTP

Two repeats per cell; values are tok/s, C1 peak in bold.

| Protocol | C | `decode_aggregate` | `wall_aggregate` | Repeats | Energy J |
|---|---:|---:|---:|---|---|
| `sparkdash-structured-count-200` | 1 | **142.3** | 128.5 / 131.9 | 140.0, 142.3 | 336.2, 319.9 |
| `sparkdash-structured-count-200` | 2 | **237.2** | 221.7 / 205.5 | 237.2, 217.9 | 442.6, 448.2 |
| `sparkdash-structured-count-200` | 4 | **289.8** | 269.0 / 278.5 | 279.8, 289.8 | 686.4, 692.7 |
| `sparkdash-prose-600` | 1 | **72.0** | 69.9 / 67.8 | 72.0, 69.7 | 961.5, 1003.5 |
| `sparkdash-code-clamp` | 1 | **129.4** | 121.1 / 121.3 | 129.1, 129.4 | 591.4, 601.6 |
| `sparkdash-json-catalog` | 1 | **84.2** | 49.0 / 51.5 | 77.2, 84.2 | 76.7, 79.6 |

- `tools-omp-v1`: `tool_calls_present=1`, `get_weather`, XML false, 39 completion tokens,
  wall 1.04 s, `burst_flag=true` (tiny tool call).
- `maths-numeric-v1`: `exact_match=0` against truth `1267`; answers `1123` and `1147`;
  flagged `decode_is_tiny_sample=true` with 3.57× repeat divergence (3-token samples; not a speed lane).
- JSON catalog returned a valid object and stopped at 37–38 tokens (`finish_reason=stop`),
  not a full 400-token sample.
- Repeat divergence stayed within 1.00–1.09× on all non-maths lanes; all repeats garble-clean.

## Concurrency sweep — `sparkdash-conc-sweep-v1`

Prose-600, T=0, thinking off, empty KV, unique salt per stream.

| Rung | n_ok/n | `decode_aggregate` | `wall_aggregate` | Per-stream mean / min | TTFT med / max s | Tokens | Energy J (n) |
|---|---:|---:|---:|---|---|---:|---|
| C1 | 1/1 | **71.49** | 68.96 | 71.49 / 71.49 | 0.31 / 0.31 | 600 | 979.9 (6) |
| C2 | 2/2 | **104.54** | 102.42 | 53.07 / 52.83 | 0.35 / 0.46 | 1200 | 1412.7 (7) |
| C4 | 4/4 | **144.68** | 142.63 | 37.62 / 36.63 | 0.59 / 0.89 | 2400 | 2172.4 (10) |
| C8 | 8/8 | 143.50† | 142.45 | 36.95 / 35.78 | 8.91 / 17.66 | 4800 | 4397.0 (17) |

† C8 exceeds the recipe's 4-slot ceiling (`max_num_seqs_ceiling=4`): it is a queued measurement
and is excluded from the chart/headline. The ladder stopped at C8 with
`stop_reason=max_num_seqs_ceiling_4_reached_at_C8`.

## Night 2 — depth ladder

### Retrieve (`needle-5-50-95-v1`)

| Target | Actual prompt_tokens | `n_hit` | `prefill_tok_s` | TTFT s | Energy J (n) |
|---:|---:|---:|---:|---:|---:|
| 8k | 8,056 | 3/3 | 2,653.3 | 3.04 | 489.6 (4) |
| 32k | 32,177 | 3/3 | 2,714.7 | 11.85 | 1,809.5 (7) |
| 128k | 128,466 | 3/3 | 2,579.4 | 49.80 | 7,709.2 (23) |
| 256k | 256,929 | 3/3 | 2,288.8 | 112.25 | 17,389.8 (50) |
| 512k | 513,794 | 3/3 | 1,879.9 | 273.31 | 42,075.9 (121) |
| 900k | 882,024 | 3/3 | 1,521.0 | 579.91 | 89,002.7 (260) |

**18/18** hits. Truth is `usage.prompt_tokens`, not the pack target; retrieval stays separate from garble (0 garbled).

### Decode after fill (`ctx-decode-256-v1`)

| Target | Actual prompt_tokens | `decode_aggregate` | `prefill_tok_s` | TTFT s | Energy J (n) |
|---:|---:|---:|---:|---:|---:|
| 8k | 8,037 | **59.8** | 2,103.2 | 3.82 | 936.3 (6) |
| 32k | 32,182 | **68.0** | 2,767.8 | 11.63 | 2,245.4 (9) |
| 128k | 128,557 | **67.2** | 2,549.1 | 50.43 | 8,291.4 (27) |
| 256k | 256,931 | **57.6** | 2,251.3 | 114.12 | 18,131.4 (55) |
| 512k | 513,839 | **60.4** | 1,836.7 | 279.76 | 42,804.9 (128) |
| 900k | 882,037 | **58.1** | 1,521.4 | 579.76 | 89,420.3 (269) |

Decode holds in the high-50s / mid-60s across the full 882k ladder.

### Job at depth (`job-at-depth-v1`)

Streaming for every lane; token counts are actual `usage.prompt_tokens`.

| Lane | 32k pt / decode / prefill | 128k pt / decode / prefill | 256k pt / decode / prefill |
|---|---|---|---|
| structured | 32,120 / **135.8** / 2,808 | 128,486 / **132.6** / 2,553 | 256,987 / **125.6** / 2,309 |
| prose | 32,197 / **68.6** / 2,707 | 128,567 / **66.6** / 2,582 | 256,993 / **65.5** / 2,297 |
| code | 32,226 / **127.4** / 2,685 | 128,571 / **114.4** / 2,573 | 256,970 / **118.8** / 2,314 |
| tools† | 32,384 / **202.9** / 2,750 | 128,785 / **197.6** / 2,541 | 257,235 / **192.3** / 2,302 |

† Tools rows are 39-token native `tool_calls` (get_weather, XML false) with `burst_flag=true`
under Rule 21.1; they are parser checks, not decode speed lanes. All other rows are burst-clean.

## Night 3 — 35k agent towers

Token-calibrated with `/v1/tokenize`; actual `usage.prompt_tokens` lands in the 34k–36k band.
Both turns run thinking off with tools attached. Every turn also has a same-shape non-streaming
wall companion (Rule 21.5); printed decode uses the companion when stream and wall disagree by
more than 10% or stream beats wall arithmetic.

| Protocol | Prompt tokens | Completion | Streamed all-delta | Wall-companion decode | Printed decode | Tools / XML | Ratio vs prose C1 |
|---|---:|---:|---:|---:|---:|---|---:|
| `omp-tower-35k-v1` | 35,420 | 39 | 147.2 | 52.2 | **52.2** | `bash`, XML false | 0.74 |
| `hermes-research-app-35k-v1` | 35,404 | 130 | 85.3 | 84.9 | **84.9** | `web_search` ×3, XML false | 1.20 |

Both are tool-call first turns (OMP called `bash`; Hermes called `web_search` three times), not
long HTML generates; both are marked `decode_is_tiny_sample` and stay below the Rule 21.6 1.5×
ceiling. Hermes sits inside the expected 0.8–1.4 mixture band; OMP's 39-token turn falls below
it as a tool-call shape, not a decode anomaly.

## Read

- **New checkpoint, new comparison cell.** This is `DeepSeek-V4.1-Flash-1214` EXL3 `mul1`
  2.92 bpw on TensorFold `83b5b7f1` + 74 patches. Do not chart it against 1017 isolates as if
  they were the same weights or engine patch set.
- **128k/256k/512k/900k ladder is real up to 882,037 prompt tokens** on the configured 1,048,576
  native window and 2,097,152 shared pool. Deepest measured prompt: **882,037** (`ctx-decode-256`).
- **Concurrency ceiling is 4** (`PARALLEL=4`). C4 aggregate is 144.68 tok/s; C8 completed but
  queued (TTFT max 17.66 s) and is marked over-cap.
- **Energy rail is per row:** every multi-row isolate and concurrency rung carries
  `rail=gpu_nvidia_smi`, `nodes=2`, `mean_w`, `mean_pair_w`, `joules`, `n_samples` (all sampled
  ≥ 2). Representative totals: C1 structured 336/320 J, C1 prose 962/1004 J, concurrency
  C1/C2/C4 980/1413/2172 J, needle 900k 89,003 J, ctx-decode 900k 89,420 J.
- **Quality flags:** garble 0/0 across every cell; maths `exact_match=0` with both repeats
  scored (`1123`, `1147`) and tiny-sample/repeat-divergence flags recorded; burst flags true
  only on the 39-token tools rows; no frozen protocol files were modified.

## Sources

- Workspace lineage: `sparks/lineage/strains.yml`, `checkpoints.yml`, `edges.yml`, `MAP.md`;
  occupancy: `sparks/inventory/PORTMAP.md`; `sparks/lineage/audit.json` (0 errors).
- Isolates in this repo: `runs/2026-12-16/2026-12-16_8007-dsv411214_*.json` (12 isolates);
  launch receipt: `runs/2026-12-16/launch_receipt.json`.
- Run prefix: `2026-12-16_8007-dsv411214_`; scripts: `yume_arasaki_night1_dsv411214.py`,
  `yume_arasaki_night23_dsv411214.py`, `yume_arasaki_conc_sweep_dsv411214.py`.
- Recipe/clone notes: recipe checkout `f0e2a372bf9687d762f57b947834fbf6ce3ebeba` (v1214),
  image `tensorfold-dsv41:dsv41-mul1-tp2-c2340e605303`.
