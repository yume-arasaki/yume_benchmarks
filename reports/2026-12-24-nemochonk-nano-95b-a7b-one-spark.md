# NemoChonk Nano 95B-A7B Preview on one DGX Spark — Variant E, 1M window, full agent grid and reasoning-budget study (2026-12-24)

2026-12-24 · [@yume_arasaki](https://x.com/yume_arasaki)

![NemoChonk Nano 95B-A7B Preview on one DGX Spark — agent grid dashboard](../assets/2026-12-24-nemochonk-nano-95b-a7b-one-spark.png)

Mistral's NemoChonk Nano 95B-A7B Preview, served through tonyd2wild's Variant E recipe on one
NVIDIA DGX Spark, ran the house Yume_Arasaki agent grid, three reasoning-budget follow-up
campaigns and a 1M-token needle ladder. The recipe gives one GB10 box a 95B-class model with a
working **1,048,576-token** window, **21/21** needle retrieval across seven depths, native tool
calls and clean JSON on both samples, at roughly **59–60 visible tok/s** on prose and **187
visible tok/s** combined at C16. The same grid also exposed a reasoning-budget failure mode: 42
responses exhausted their original token allowance without visible text. Two follow-up
campaigns measure how much of that is budget and how much is instruction shape.

**Strain:** `nemochonk-nano-95b-a7b/vllm-tp1/tonyd2wild/340d87d`
**Recipe:** [tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark) `@340d87d68cd44bc9f7c4ee44d89de993028b1b9a`
**Checkpoint:** [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) @ `001e8a39c5a0559a4da5683056bcc5547f0a2a18` (four shards + `tekken.json` SHA-256 OK; 63,290,582,542 bytes)
**Engine:** vLLM Mistral fork `16916ca` + tonyd2wild patches; image `vllm/vllm-omni:nightly-f6e0087788a977e906200deb77e2605f5a9ca5d1` (`sha256:83ed4af2…`)
**Serve:** single DGX Spark `spark-2` **:8015**, TP=1, MTP=3, served id `nemochonk-nano`, `max_model_len=1048576`, `max_num_seqs=16`, `max_num_batched_tokens=8192`, GPU memory utilization 0.75, `reasoning_effort=low`, T=0, top_p=1, streaming, unique salt per prompt

## Headline

| | |
|---|---|
| Configuration | Variant E: online INT4 group size 16 with selective MXFP8 retention; TP=1; MTP 3; reasoning low |
| Context / KV | 1,048,576-token window; **31.01 GiB / 5,092,104 tokens** in the live restart-cycle-2 log (4.86× at 1M); initial-start log recorded 32.64 GiB / 5,297,707 tokens (5.05×); model load **55.93 GiB** |
| Empty-cache single request | structured count-200 **84.48** tok/s C1 peak (400-token cap, truncated); prose **59.60 / 58.48** visible tok/s recovered (`prose-reasoning-recovery-v1`); code **83.42**; JSON **57.82**; maths **2/2 `1267`** |
| Correctness highlights | needle **21/21**; JSON **2/2 valid** with all five keys; tools **2/2 `get_weather` Tokyo**, zero XML; structured 4-stream recovery **4/4 complete 1–200** |
| Concurrency | C1 **60.41** → C2 **86.95** → C4 **95.69** → C8 **142.71** → C16 **186.87** visible aggregate tok/s; C16 per-stream mean **17.57**, min **16.05** |
| Waits | C1 first-visible median 23.67 s → C16 **71.21 s** median / **106.63 s** max; C16 TTFT median 3.23 s; max running 16; max waiting 0 |
| Prefill | needle **3,150 tok/s** at 32,793 pt → **1,290 tok/s** at 1,000,008 pt; bounded depth ladder **3,040** at 32,839 pt → **1,291** at 999,955 pt |
| Deepest two jobs | needle **1,000,008** prompt tokens, **3/3**, wall **832.79 s**; bounded exact-10 answer **999,955** prompt tokens, first visible **804.06 s**, **71.86** visible tok/s during writing |
| Reasoning discovery | original grid **42 empty** responses; recovery **35 of 42** produced visible text; **7** open-ended ctx tests still exhausted 8,192 tokens; bounded 8K **B 3/3** at 4,096 vs open-ended **A 0/3** at 4,096 and **1/3** at 8,192 |
| Energy | GPU rail only (`nvidia-smi`, single Spark): prose C1 recovery **1,781 / 2,248 J**; C16 **10,012 J** for 16 responses (**626 J/response**); bounded 8K B **565–682 J** per complete answer; all rows sampled ≥ 2 |

## Model, checkpoint and recipe provenance

- **Model:** Mistral NemoChonk Nano 95B-A7B Preview (`nemochonk-nano-95b-a7b`), a Mistral 5
  family checkpoint, served with the Mistral tokenizer (`tekken.json`, 32 MiB).
- **Checkpoint:** `mistralai/NemoChonk-Nano-95B-A7B-Preview` at revision
  `001e8a39c5a0559a4da5683056bcc5547f0a2a18`; four `consolidated-*.safetensors` shards plus
  tokenizer, 63,290,582,542 bytes; all five files passed `weights.sha256` at load and again in
  the campaign preflight/postflight receipts. `weights.sha256` is the recipe's own manifest.
- **Recipe:** `tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark` at full revision
  `340d87d68cd44bc9f7c4ee44d89de993028b1b9a` (short `340d87d`), variant `E`.
- **Engine:** vLLM Mistral fork `16916ca` plus tonyd2wild patches (`all_patches.diff`);
  server fingerprint `vllm-0.1.dev1+g16916ca8d.d20261223-874efa7f`; image
  `vllm/vllm-omni:nightly-f6e0087788a977e906200deb77e2605f5a9ca5d1`
  (`sha256:83ed4af2c538c67cb594874f64ab6eec0dcdde577f084cc99193a55d3d2c8c71`).
- **Reasoning cannot be disabled** on this Mistral tokenizer path. `reasoning_effort` accepts
  `low`, `high`, `max`; `none` returns HTTP 400 and `chat_template_kwargs` is rejected. Every
  cell here ran `reasoning_effort=low`; reasoning streams on `delta.reasoning`. Original grid
  isolates flag `reasoning-on-low`; all-delta rates include reasoning tokens, so they are kept
  separate from visible-answer rates.

## Quantization, engine, speculative decoding and memory

- **Variant E quantization:** online INT4 with group size 16 and selective MXFP8 retention
  (`VLLM_ML5_ONLINE_INT4=1`, `VLLM_ML5_INT4_GROUP_SIZE=16`, `VLLM_ML5_INT4_LM_HEAD=1`,
  `VLLM_ML5_KEEP_ATTN=1`, `VLLM_ML5_KEEP_LATENT=1`). Vision encoder attention uses TORCH_SDPA.
- **Speculative decoding:** MTP 3 (`--speculative-config {"method":"mtp","num_speculative_tokens":3}`).
  The serve log warns that `num_speculative_tokens > 1` runs multiple forwards on the same MTP
  layer and may lower acceptance; no acceptance-rate receipt was captured in these campaigns, so
  the numbers are delivered end-to-end rates, not draft-acceptance claims.
- **Memory:** model load **55.93 GiB** in 72.28 s; init engine 23.30 s; two restart cycles
  measured ready after 116 s and 120 s. Preflight/final host memory left **21 GiB** available out
  of 121 GiB.
- **KV capacity — an honest discrepancy:** the initial start log (2026-12-23T01:19Z) reports
  **32.64 GiB** available KV and **5,297,707 tokens** (5.05× at 1,048,576), which is the value
  recorded in the lineage and handoff manifests. The final live process, started by restart
  cycle 2 at 2026-12-23T01:25:58Z (serve log 2026-12-23T01:27Z, EngineCore pid 2887, still the
  process running during the 2026-12-24 grid), logged **31.01 GiB** available KV and
  **5,092,104 tokens** (4.86× at 1,048,576). The grid ran on the latter process; both receipts
  are preserved in the public launch receipt. Everything below fits inside the 1,048,576 window
  and 5,092,104-token pool.
- **Context headroom:** the deepest bounded prompt was **999,955** tokens with `max_tokens=4096`,
  leaving **44,525** tokens of window; the deepest needle prompt was **1,000,008** tokens. The
  serve's own `gpu_memory_utilization=0.75` warning notes a 91.27 GiB cap and 22.12 GiB free
  device memory kept outside KV.

## Empty-cache single-request performance

Two campaigns contribute here. The original 2026-12-24 full grid ran all 12 house protocols with
the frozen budgets; where reasoning consumed the whole allowance, a follow-up 2026-12-25
recovery campaign reran the affected cells with natural EOS at `max_tokens=4096` and one 8192
retry. Protocols and budgets are distinct; original failures are kept.

| Protocol / campaign | C | `decode_aggregate` / visible tok/s | Wall tok/s | Repeats | Tokens (comp / reasoning) | Finish | Flags / read |
|---|---:|---:|---:|---|---|---|---|
| `sparkdash-structured-count-200` original | 1 | **84.48** peak (77.07 second) | 77.87 / 71.70 | 2 | 400 / 73, 110 | length ×2 | truncated; counts reached 163 and 144 |
| `sparkdash-structured-count-200` original | 2 | **145.64** peak (140.76) | 134.57 / 130.52 | 2 | 800 / 91, 156 | length | truncated; streams reached 186 / 167 |
| `sparkdash-structured-count-200` original | 4 | **206.38** peak (202.50) | 186.73 / 186.84 | 2 | 1600 / 620, 352 | length | truncated; 1 empty stream in run 1; reached 163/158/166/empty and 186/165/119/151 |
| `sparkdash-structured-count-200` recovery (C4 r1) | 4 | 63.15–90.15 visible per stream; batch visible aggregate **115.35** | — | 1 | 399 visible each | stop ×4 | **4/4 complete 1–200**; all integers present |
| `sparkdash-prose-600` original | 1 | 49.66 peak all-delta (46.55) | 45.14 / 48.07 | 2 | 600 / 599, 599 | length ×2 | **empty visible**; ineligible as visible prose rate |
| `prose-reasoning-recovery-v1` | 1 | **59.60 / 58.48** visible-only | 40.12 / 38.44 visible/wall | 2 | 2762/750, 3374/983 | stop ×2 | 2009 / 2388 visible tokens; covers collisions, resizing, time complexity |
| `sparkdash-code-clamp` original | 1 | **83.42** peak (74.57) | 79.12 / 71.16 | 2 | 600 / 103, 293 | length ×2 | truncated; **17** and **10** complete clamp definitions, cut mid-function |
| `sparkdash-json-catalog` original | 1 | **57.82** peak (55.83) | 46.26 / 48.27 | 2 | 110/71, 109/70 | stop ×2 | **2/2 valid JSON**, all five keys (`name`, `temperature_c`, `power_w`, `utilization_pct`, `sm_clock_mhz`) |
| `maths-numeric-v1` original | 1 | 71.96 peak (70.32) | 38.85 / 38.98 | 2 | 31 / 26 each | stop ×2 | **exact_match=1** (both answers `1267`); `decode_is_tiny_sample=true`, not a speed lane |
| `tools-omp-v1` original | 1 | 70.71 / 82.61 tool-call all-delta | 41.17 / 46.08 | 2 | 37/22, 39/24 | tool_calls ×2 | **2/2 `get_weather`**, args `{"city":"Tokyo"}`, XML false; tiny tool calls, not sustained generation |

Notes: `decode_aggregate` divides completion tokens by the time after the first generated delta;
for the empty-visible original prose cell that is a reasoning-generation diagnostic, not a prose
rate. Recovery prose uses visible tokens over the visible-only window. Do not splice original
structured, recovery prose and bounded cells into a single speed column; each carries its own
protocol id and budget.

## Reasoning discovery — three experiments

### 1. Original grid: 42 empty responses

The 2026-12-24 full grid ran with frozen budgets and forced generation (`ignore_eos` /
`min_tokens` on the prose, code and ctx cells). An independent raw audit counted **42
per-request responses with `finish_reason=length`, zero visible content and
`reasoning_tokens = completion_tokens − 1`**:

| Workload | Empty / total responses | Original budget |
|---|---:|---:|
| ctx-decode 8K, 32K, 128K, 256K, 512K, 900K, 1M | **7 / 7** | 256 (forced) |
| prose C1 repeats | **2 / 2** | 600 (forced) |
| prose concurrency C1/C2/C4/C8/C16 | **28 / 31** (1 + 2 + 4 + 6 + 15) | 600 (forced) |
| job-at-depth: prose 32K/128K/256K; structured 256K | **4 / 12** | 256 / 400 |
| structured C4 repeat 1, stream index 3 | **1 / 4** | 400 |
| **Total** | **42** | |

A naive recursive scan sees 44 empty-like records; the extra two are OMP/Hermes Night 3
`max_tokens=1` warm-up records with `completion_tokens=1`, `reasoning_tokens=0`, excluded from
the benchmark count. Needle retrieval, JSON, maths, tools, code, OMP and Hermes did not have
this failure in the original grid.

### 2. Reasoning-budget recovery (2026-12-25)

Protocol family `*-reasoning-recovery-v1`; separate from the frozen protocols. Initial
`max_tokens=4096`, natural EOS (no `min_tokens`, no `ignore_eos`), one retry at 8192 only when
4096 exhausted before adequate visible output, uniform budgets in concurrent batches. **48
streams** ran across the affected cells:

- **41 produced visible text; 7 remained empty** (all seven ctx-decode depths).
- Of the original **42 empties, 35 produced visible answers**; the **7 open-ended ctx tests**
  exhausted 8,192 tokens too (`reasoning_tokens=8191`, finish length, empty content).
- Recovery prose C1: **59.60 / 58.48** visible tok/s, first visible 16.36 / 21.28 s, wall 50.07 /
  62.12 s, 2009 / 2388 visible tokens, 750 / 983 reasoning tokens.
- Recovery concurrency: **31/31 streams visible**, all batches complete; one C8 stream hit the
  4096 cap after 2348 visible tokens. Ladder in the concurrency section.
- Recovery job-at-depth: prose 32K / 128K / 256K became **59.12 / 57.86 / 58.48** visible tok/s
  (first visible 25.38 / 72.10 / 163.61 s); the 256K row still hit the 4096 cap with 1321
  visible tokens. Structured 256K completed with **200/200 numbers** at 90.25 visible tok/s.
- Recovery structured C4: **4/4 complete 1–200**, 399 visible tokens each, zero retries, zero
  garble.
- Failed attempts retained: e.g. ctx attempts at 4096 plus 8192 are both stored; recovery ctx
  spent 4,969–7,009 J on the final 8192 attempt and still produced no visible text.

### 3. Controlled bounded-prompt experiment (2026-12-25)

Protocol `ctx-bounded-reasoning-control-v1`: three paired 8K repetitions at ~8192 prompt tokens,
same filler and salt within each pair, fresh salts between pairs, alternating order (A→B, B→A,
A→B), `max_tokens=4096` natural EOS, one 8192 retry for empty or incomplete. Instruction A was
the original open-ended list ("...write a long numbered list of unique RoCEv2 facts until the
token limit"); instruction B required "a numbered list of exactly 10 unique RoCEv2 facts. Write
one sentence per fact. Stop after fact 10." The bounded instruction changed **length, format and
stopping rule together**.

| Pair / variant | Order | Prompt tokens | Max | Comp | Reasoning | Visible | Items | First visible | Finish | Complete | Retry | Energy J (failed J) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|---:|
| r1 A | 1st | 8205 | 8192 | 6875 | 5066 | 1806 | 120 | 98.72 s | stop | yes | 4096 empty → 8192 | 4757.88 (3067.91) |
| r1 B | 2nd | 8215 | 4096 | 773 | 547 | 223 | 10 | 11.71 s | stop | yes | none | 564.94 (0) |
| r2 B | 1st | 8215 | 4096 | 759 | 571 | 185 | 10 | 13.74 s | stop | yes | none | 682.02 (0) |
| r2 A | 2nd | 8205 | 8192 | 8192 | 8191 | 0 | 0 | null | length | no | 4096 empty → 8192 empty | 5790.68 (8957.83 total) |
| r3 A | 1st | 8175 | 8192 | 8192 | 8191 | 0 | 0 | null | length | no | 4096 empty → 8192 empty | 5320.38 (8797.28 total) |
| r3 B | 2nd | 8185 | 4096 | 883 | 632 | 248 | 10 | 12.71 s | stop | yes | none | 614.99 (0) |

Observations:

- At 4096, open-ended A produced **0/3** visible answers with 4,095 reasoning tokens each; bounded
  B produced **3/3** complete exact-10 answers at 4096 with 547–632 reasoning tokens, 185–248
  visible tokens, natural stop, all items distinct and on-topic by keyword heuristic.
- At 8192, A recovered once: r1 emitted **120 distinct one-sentence items** (1806 visible tokens,
  natural stop, 5,066 reasoning tokens, first visible 98.72 s). Repeats 2 and 3 exhausted all
  8,191 reasoning tokens with empty content.
- The gate threshold was 2-of-3 complete visible answers for B. B passed **3/3**, so the
  simple-household C diagnostic was gated out and the Phase 2 depth ladder ran. The A result is
  preserved: bounding the prompt is not the only path to visible text, and the experiment does
  not isolate a single wording change from the combined length/format/stop changes.

**Phase 2 bounded depth ladder** — exact prompt B, fresh salt per depth, 4096 natural EOS, 8192
retry available but unused:

| Depth | Prompt tokens | Comp / reasoning / visible | First visible | Visible tok/s | All-delta tok/s | Visible tok/s incl. wait | Wall s | Energy J (n; mean W) | J/completion tok | Whole-request J/visible tok | Finish |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---|
| 8K baseline (3 reps) | 8215 / 8215 / 8185 | 773/547/223 · 759/571/185 · 883/632/248 | 11.71 / 13.74 / 12.71 s | 81.61 / 86.63 / 94.76 | 56.20 / 57.90 / 60.37 | 15.38 / 11.62 / 16.14 | 14.50 / 15.92 / 15.36 | 564.94 / 682.02 / 614.99 (18/18/19; 37.0/40.5/37.4) | 0.731 / 0.899 / 0.696 | 2.533 / 3.687 / 2.480 | stop ×3 |
| 32K | 32839 | 777 / 591 / 183 | 22.40 s | 86.17 | 56.45 | 7.45 | 24.57 | 1310.05 (27; 49.76) | 1.686 | 7.159 | stop |
| 128K | 131044 | 1124 / 930 / 191 | 64.05 s | 85.82 | 58.32 | 2.88 | 66.28 | 4241.42 (68; 61.67) | 3.774 | 22.206 | stop |
| 256K | 262135 | 930 / 713 / 214 | 123.31 s | 82.05 | 54.69 | 1.70 | 125.93 | 8826.91 (123; 68.85) | 9.491 | 41.247 | stop |
| 512K | 524263 | 2741 / 2537 / 201 | 327.72 s | 86.35 | 58.40 | 0.61 | 330.06 | 23007.62 (318; 68.77) | 8.394 | 114.466 | stop |
| 900K | 900010 | 2410 / 2184 / 223 | 701.58 s | 80.07 | 52.81 | 0.32 | 704.44 | 50200.60 (671; 70.84) | 20.830 | 225.115 | stop |
| 1M | 999955 | 1337 / 1122 / 212 | 804.06 s | 71.86 | 41.58 | 0.26 | 807.03 | 58136.15 (756; 71.66) | 43.483 | 274.227 | stop |

All six additional depths completed exactly 10 non-empty numbered items, natural stop, zero
retries, zero truncation, zero duplicate items, zero garble, and stayed under the window
(999,955 + 4,096 leaves 44,525 tokens). Visible writing speed held at **71.86–86.35 tok/s**
from 32K to 1M; wall time was dominated by prefill (and up to 44.6 s of reasoning lead on top of
TTFT). Prefix-cache counters at 900K and 1M reported hits (564,608 and 1,693,824 tokens), while
observed first-delta timing (658.8 s and 774.9 s) matches cold prefill (~1,366 and ~1,291 tok/s);
the raw counters are retained, the timing interpretation is explicit.

**Practical implication for users:** reasoning shares the token budget with the answer. Explicit
output requirements and a stopping rule, with at least 4,096 tokens of headroom and one larger
retry if needed, produced reliable answers here; the open-ended prompt needed substantially more
reasoning and failed more often. Because the bounded instruction changed multiple dimensions at
once, this is an operational result rather than evidence that one phrase is the cause.

## Prefill throughput versus actual prompt depth

### Needle retrieval — `needle-5-50-95-v1`

One shared filler pack per depth; three needles planted at 5%, 50%, 95%; truth is actual
`usage.prompt_tokens`, not the pack target.

| Target | Actual prompt tokens | `n_hit` | Prefill tok/s | TTFT s | Wall s | Completion / reasoning | Energy J (n) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 8k | 8,169 | **3/3** | 2,889.4 | 2.83 | 3.59 | 55 / 32 | 210.5 (6) |
| 32k | 32,793 | **3/3** | 3,150.5 | 10.41 | 11.23 | 56 / 34 | 765.5 (12) |
| 128k | 131,159 | **3/3** | 2,832.0 | 46.31 | 47.15 | 58 / 35 | 3,381.1 (47) |
| 256k | 262,113 | **3/3** | 2,436.4 | 107.58 | 108.42 | 56 / 35 | 8,018.5 (103) |
| 512k | 524,286 | **3/3** | 1,875.8 | 279.50 | 280.73 | 88 / 65 | 20,613.2 (266) |
| 900k | 900,030 | **3/3** | 1,392.8 | 646.18 | 648.48 | 137 / 119 | 46,872.3 (614) |
| 1M | 1,000,008 | **3/3** | 1,289.9 | 775.23 | 832.79 | 210 / 186 | 60,025.8 (795) |

**21/21** hits. Prefill falls from 3,150 to 1,290 tok/s as the prompt grows from 32.8K to 1.0M
(2.44×), while TTFT grows from 10.4 s to 775.2 s. At 1M, the answer itself took 57.6 s after
TTFT (completion 210 tokens, all-delta 3.65 tok/s; the tiny per-delta figure is not a generation
rate). Retrieval is not general long-context comprehension: three planted codes per depth is a
recall check, not an evaluation of reasoning over a million tokens.

### Original ctx-decode and recovery context tests

`ctx-decode-256-v1` forced 256 tokens of the open-ended RoCEv2 list; every depth was empty of
visible text and 255/256 tokens were reasoning. Its `decode_tok_s` values (28.55 at 8K, 33.23 at
32K, 39.68 at 128K, 45.27 at 256K, 53.55 at 512K, 43.50 at 900K, 48.93 at 1M) are all-delta
reasoning-generation diagnostics, not visible generation. Cold prefill/TTFT for that campaign:

| Target | Prompt tokens | Prefill tok/s | TTFT s | Wall s | Energy J (n) |
|---:|---:|---:|---:|---:|---:|
| 8k | 8,175 | 2,338.4 | 3.50 | 12.46 | 698.5 (15) |
| 32k | 32,756 | 2,826.9 | 11.59 | 19.29 | 1,170.0 (20) |
| 128k | 131,052 | 2,351.7 | 55.73 | 62.18 | 3,961.4 (63) |
| 256k | 262,125 | 2,367.4 | 110.72 | 116.38 | 8,349.8 (112) |
| 512k | 524,282 | 1,874.4 | 279.71 | 284.49 | 20,798.1 (268) |
| 900k | 900,000 | 1,392.4 | 646.38 | 652.26 | 47,082.7 (585) |
| 1M | 999,969 | 1,305.6 | 765.91 | 771.15 | 55,617.6 (674) |

The 2026-12-25 recovery repeated the same open-ended instruction with 4096→8192 natural EOS;
all seven depths again exhausted at 8191 reasoning tokens with zero visible content (8192
completion tokens, finite length; cache-assisted retry TTFT is not a cold prefill number).

## Long-context jobs and time to first visible text

Bounded prompt B supplies the usable long-context curve. First visible text means the first
visible-content delta, after prefill and reasoning; TTFT (first generated delta) is lower:

| Depth | Prompt tokens | TTFT (first delta) | First visible | Reasoning lead | Prefill method / note |
|---|---:|---:|---:|---:|---|
| 8K B (3 reps) | 8215 / 8215 / 8185 | 0.745 / 2.808 / 0.738 s | 11.71 / 13.74 / 12.71 s | 10.97 / 10.93 / 11.97 s | pair-shared filler caches 7,040 tokens for the second request; r2 is cold (2,926 tok/s) |
| 32K | 32,839 | 10.80 s | 22.40 s | 11.59 s | 3,039.8 tok/s cold |
| 128K | 131,044 | 47.01 s | 64.05 s | 17.04 s | 2,787.9 tok/s cold |
| 256K | 262,135 | 108.92 s | 123.31 s | 14.39 s | 2,406.7 tok/s cold |
| 512K | 524,263 | 283.12 s | 327.72 s | 44.60 s | 1,851.7 tok/s cold |
| 900K | 900,010 | 658.81 s | 701.58 s | 42.78 s | 1,366.1 tok/s cold-equivalent |
| 1M | 999,955 | 774.88 s | 804.06 s | 29.18 s | 1,290.5 tok/s cold-equivalent |

Prefill method: `usage.prompt_tokens / time_to_first_generated_delta_s` from the client stream;
all prompts were calibrated with the container MistralTokenizer and checked against actual
`usage.prompt_tokens`. Job-at-depth recovery adds: prose 32K/128K/256K first visible **25.38 /
72.10 / 163.61 s**, visible 1625 / 2483 / 1321 tokens, visible decode 59.12 / 57.86 / 58.48
tok/s; structured 256K first visible 108.71 s, 399 visible tokens, 90.25 visible tok/s.

## Job-at-depth and native tool calls

Original `job-at-depth-v1` (frozen 256-token prose / 400-token structured and code budgets):

| Depth | Structured | Prose | Code | Tools |
|---:|---|---|---|---|
| 32K | 78.25 tok/s; 400 cap; 103 reasoning; truncated | 56.82 all-delta; 256 cap; **empty visible** | 67.41; 256 cap; 207 reasoning; truncated | 79.36; 26 tok; `get_weather` Tokyo; tiny sample |
| 128K | 83.54; 400 cap; 83 reasoning; truncated | 54.26 all-delta; 256 cap; **empty visible** | 66.24; 256 cap; 216 reasoning; truncated | 55.02; 67 tok; `get_weather` Tokyo |
| 256K | 75.18; 400 cap; 399 reasoning; **empty visible** | 50.58 all-delta; 256 cap; **empty visible** | 64.06; 256 cap; 233 reasoning; truncated | 65.89; 76 tok; `get_weather` Tokyo |

Recovery `job-at-depth-reasoning-recovery-v1` recovered the prose rows and the 256K structured
row:

| Lane / depth | Prompt tokens | Comp / reasoning / visible | Visible tok/s | First visible | Finish | Correctness | Energy J (n; mean W) | J/visible whole request |
|---|---:|---:|---:|---:|---|---|---:|---:|
| prose 32K | 32,767 | 2317 / 689 / 1625 | 59.12 | 25.38 s | stop | 1625 visible tokens | 2,339.6 (56; 42.92) | 1.440 |
| prose 128K | 131,033 | 3704 / 1218 / 2483 | 57.86 | 72.10 s | stop | 2483 visible tokens | 6,047.9 (117; 50.999) | 2.436 |
| prose 256K | 262,127 | 4096 / 2773 / 1321 | 58.48 | 163.61 s | length (cap) | 1321 visible tokens, adequate | 11,086.9 (184; 57.986) | 8.393 |
| structured 256K | 262,119 | 477 / 75 / 399 | 90.25 | 108.71 s | stop | **200/200 integers** | 8,218.7 (107; 71.591) | 20.598 |

**Native tools:** `tools-omp-v1` passed **2/2** (`tool_calls` with `get_weather`, arguments
`{"city":"Tokyo"}`, no XML, content empty as expected; completion 37/39, reasoning 22/24, wall
0.90/0.85 s). Job tools passed **3/3** at 32K/128K/256K with native `tool_calls` and valid JSON
arguments; OMP and Hermes turns below also returned native tool calls with valid JSON arguments
and no XML. Limitations: these are parser checks and first-turn tool requests, not executed
tool loops; `--enable-auto-tool-choice` means function choice is model-driven; the serve warns
that tool calls are unconstrained with structured outputs when `tool_choice=auto`, and vision is
present but untested in this grid.

## OMP and Hermes — warm-cache 35K single-turn measurements

Both turns ran with a warm prompt cache (a 1-token warm-up request then the measured turn) and
`max_tokens=2048`; **prefill ~45k tok/s is a warm-cache figure, not cold prefill**. Printed
decode uses the same-shape non-streaming wall companion per Rule 21.5; both stream and companion
are shown.

| Protocol | Prompt tokens | Comp / reasoning | Tools (all args valid JSON) | XML | TTFT | First content | Wall s | Stream all-delta | Wall-companion printed | Disagreement | Energy J (n) | Ratio vs prose C1 |
|---|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `omp-tower-35k-v1` | 34,819 | 100 / 84 | `bash` (28 chars) | false | 0.771 s | 2.390 s | 2.517 | 57.39 | **56.43** | 1.7% | 130.62 (5) | 1.173 |
| `hermes-research-app-35k-v1` | 34,892 | 388 / 285 | `web_search` ×2 + `terminal` (104/72/68 chars) | false | 0.775 s | 6.255 s | 7.994 | 53.75 | **51.29** | 4.8% | 334.78 (10) | 1.066 |

OMP's 100-token turn is flagged `decode_is_tiny_sample=true`: it is a first tool-call request, not
a sustained generation lane. Hermes also emitted 153 characters of visible prose before its tool
calls. Both sit inside the Rule 21.6 0.8–1.4× mixture band against prose C1. Neither turn executes
the requested tools or completes the task; they are single-turn client measurements, not
autonomous agent workflows.

## Concurrency C1–C16

The original `sparkdash-conc-sweep-v1` ran prose-600 with forced 600-token generation; 28 of 31
streams exhausted the budget with empty visible content. Its all-delta aggregate figures (C1
48.37, C2 78.13, C4 117.07, C8 164.61, C16 215.94 tok/s) are reasoning diagnostics and are not
usable-output throughput. The recovery sweep `prose-conc-sweep-reasoning-recovery-v1` reran
complete concurrent batches at 4096 natural EOS with a uniform batch budget:

| Rung | OK / visible / adequate | Visible agg tok/s | All-delta agg tok/s | Per-stream visible mean / min | TTFT median / max | First visible median / max | Max running / waiting | Energy J (n; mean W) | J/visible whole request | J/response |
|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| C1 | 1/1/1 | **60.41** | 55.11 | 60.41 / 60.41 | 0.41 / 0.41 s | 23.67 / 23.67 s | 1 / 0 | 2,152.81 (63; 36.46) | 1.079 | 2,152.81 |
| C2 | 2/2/2 | **86.95** | 84.79 | 48.68 / 46.51 | 0.59 / 0.70 s | 23.72 / 24.31 s | 2 / 0 | 3,175.05 (86; 38.58) | 0.626 | 1,587.53 |
| C4 | 4/4/4 | **95.69** | 119.12 | 36.34 / 33.53 | 1.06 / 1.16 s | 37.06 / 47.24 s | 4 / 1 | 4,385.78 (112; 40.94) | 0.503 | 1,096.44 |
| C8 | 8/8/8 | **142.71** | 170.20 | 25.48 / 24.04 | 1.74 / 1.96 s | 65.08 / 88.32 s | 8 / 0 | 7,166.41 (172; 42.61) | 0.392 | 895.80 |
| C16 | 16/16/16 | **186.87** | 232.99 | 17.57 / 16.05 | 3.23 / 3.88 s | 71.21 / 106.63 s | 16 / 0 | 10,012.46 (227; 45.62) | 0.284 | 625.78 |

Complete batches: 31/31 streams returned adequate visible text, zero failures, zero garble;
C1/C2/C4/C8/C16 visible tokens sum 1,996 / 5,068 / 8,726 / 18,300 / 35,273 and reasoning tokens
sum 1,104 / 1,789 / 3,842 / 9,922 / 15,113. One C8 stream hit the 4096 cap with 2348 visible
tokens and is retained. C4 showed a transient `max_waiting_observed=1`; other rungs had zero
waiting. TTFT here is time to first generated delta; first-visible includes reasoning lead.
These are 4096-budget prose batches with reasoning on; do not splice them onto blank-KV 600-token
throughput from other strains.

## GPU energy, power and sample counts

Every energy value is **single-Spark GPU-rail `nvidia-smi` only** (`nodes=1`,
`rail=gpu_nvidia_smi`), timestamped samples integrated by trapezoid; it is not wall power and
does not include the CPU, DRAM, CX7, SSD or idle hours. Each attempt/cell/rung has its own
measurement; no grid total is summed. All quoted rows have ≥ 2 valid samples (lowest n = 3).
`J per visible token` is whole-request energy including reasoning and prompt processing; it is
null where visible output is empty.

- **Empty-cache C1 (original grid):** structured C1 190.31 / 193.37 J (n=8, mean 28.96 / 30.96 W;
  0.476 / 0.483 J per completion token); C2 214.65 / 229.86 J (n=8/9); C4 325.56 / 333.41 J
  (n=11); prose 481.44 / 454.73 J (n=16/15, empty visible); code 278.10 / 309.92 J (n=10/11);
  JSON 84.43 / 80.90 J (n=4); maths 32.09 / 32.15 J (n=3); tools 35.76 / 33.51 J (n=3).
- **Recovery usable cells:** prose C1 1,780.56 / 2,248.42 J (n=57/68, mean 34.03/35.74 W;
  0.886 / 0.942 J per visible token whole request); concurrency table above (1,079 → 284 mJ per
  visible token; 2,153 → 626 J per response); job prose 2,339.6 / 6,047.9 / 11,086.9 J and
  structured 256K 8,218.7 J; structured C4 batch 633.92 J (n=18, mean 38.14 W, 0.397 J per
  visible token whole request, 158.48 J per complete response).
- **Depth ladders:** needle 210.5 → 60,025.8 J from 8K to 1M; original ctx 698.5 → 55,617.6 J;
  bounded B 1,310.1 J at 32K → 58,136.1 J at 1M (per-complete-answer whole-request energy 7.16 →
  274.23 J per visible token; 27 → 756 samples; mean 49.76 → 71.66 W). Failed-attempt energy is
  retained separately: bounded A r1 failed 4096 attempt 3,067.91 J; A r2 and r3 spent 8,957.83
  and 8,797.28 J across both failed attempts; A r1 answer cost 4,757.88 J on the 8192 retry.
- **Eligibility:** maths is `decode_is_tiny_sample=true` (31 tokens); OMP is tiny (100 tokens);
  tools are tiny parser turns; original prose-600 and ctx-decode-256 are marked ineligible as
  visible-rate lanes because visible content was empty. No wall-power estimate, price or API
  comparison is reported.

## Output correctness, truncations, failures and variance

- **Original failures retained:** 42 empty visible responses (breakdown above), with 7 all-delta
  ctx diagnostics and 28 concurrency empties; original structured rows truncated at 400 and
  reached only 119–186 of the requested 200 numbers; original code rows truncated at 600 with
  17 and 10 complete `clamp_NN` definitions; original prose C1 and job prose empty; original
  structured job 256K empty. Variance: repeat spread 1.096 (structured C1), 1.035 (C2), 1.019
  (C4), 1.119 (code), 1.067 (prose), 1.036 (JSON), 1.023 (maths); no garble on non-empty rows.
- **Recovery:** 35 of 42 original empties recovered; 7 ctx depths remain empty at 8192 (8191
  reasoning tokens); one C8 stream and job prose 256K truncated at 4096 after adequate visible
  text; structured C4 4/4 complete, no garble; prose/conc/job visible rows garble-clean.
- **Bounded control:** B 3/3 at 8K and 6/6 depths through 1M, all exact-10 numbered items, one
  sentence each, all distinct, on-topic heuristic 1.0, natural stop, no retries, no garble. A
  produced 120 distinct items at 8192 in r1 and 0 visible in r2/r3. No factual-accuracy score is
  claimed for either set; structural success is not factual verification.
- **Retrieval and clients:** needle 21/21; JSON 2/2 parsed; tools 2/2 + job 3/3 + OMP/Hermes
  native calls with zero XML; maths 2/2 exact but tiny-sample; no fidelity inference is drawn
  from any throughput number.
- **Known limits:** KV capacity differs between the initial-start log (32.64 GiB / 5,297,707
  tokens) and the live restart-cycle-2 process (31.01 GiB / 5,092,104 tokens), as detailed
  above; prefix-cache counters at 900K/1M did not match timing evidence; four historical
  2026-12-24 scratch launch receipts referenced by the source manifest are no longer on disk
  (the operational copies and core artifacts match). No accuracy evaluation, no price claims and
  no wall-power claim are made.

## Practical deployment recommendations

- Use Variant E on one DGX Spark when you need a **95B-class model with a real 1M retrieval
  window** on one box: 21/21 needle hits through 1,000,008 prompt tokens, valid JSON, native
  `tool_calls`, and 1,048,576-token configuration verified at the endpoint.
- **Budget tokens for reasoning plus answer.** On `reasoning_effort=low`, reasoning consumed
  547–632 tokens for bounded short answers and 4,095–8,191 tokens for open-ended long-list
  prompts. Give at least 4,096 tokens and use an explicit output requirement and stop rule; keep
  a retry budget for open-ended jobs.
- **Keep interactive context lean.** First visible text is 22 s at 32K, 123 s at 256K, 702 s at
  900K and 804 s at 1M with the bounded prompt; visible decode holds at ~72–86 tok/s, so the
  wait is prefill/reasoning, not writing speed. Send only the needed sections for chat; reserve
  the full window for retrieval or offline jobs.
- **Batch work that can wait.** C1 60.41 visible tok/s scales to **186.87 combined** at C16
  (17.57 average per stream) at the cost of 71.2 s median / 106.6 s max first-visible waits;
  C4 gives 95.69 combined with shorter waits (37.1 s median first visible). C4 had one observed
  waiting request; C8–C16 had none under `max_num_seqs=16`.
- **Allocate enough answer budget for code and counting.** At 400–600 token caps the original
  grid truncated structured counts and clamp functions; 4,096 tokens produced complete 1–200
  counts and clean bounded answers. JSON and tool calls already stopped naturally.
- **Treat tool and retrieval checks as capability smoke tests.** They verify parser/retrieval
  behavior; they are not autonomous workflow completion or general long-context comprehension.
  Retain the original failures alongside recovery results when quoting this recipe.

## Sources

- Public report: `reports/2026-12-24-nemochonk-nano-95b-a7b-one-spark.md`; dashboard asset:
  `assets/2026-12-24-nemochonk-nano-95b-a7b-one-spark.png`.
- Public machine-readable evidence: `runs/2026-12-24/` contains 19 sanitized isolates across
  three distinct campaigns (`2026-12-24_8015-nemochonk-full_*` ×12,
  `2026-12-25_8015-nemochonk-reasoning-recovery-v1_*` ×5,
  `2026-12-25_8015-nemochonk-bounded-control-v1_*` ×2), `launch_receipt.json`,
  `evidence_manifest.json` (source-to-public hash map and sanitization rules) and `SHA256SUMS`
  (post-sanitization public hashes). Verify from the repository root with
  `sha256sum -c runs/2026-12-24/SHA256SUMS`.
- External sources: recipe [tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark)
  at `340d87d68cd44bc9f7c4ee44d89de993028b1b9a`; checkpoint
  [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
  at `001e8a39c5a0559a4da5683056bcc5547f0a2a18`.
- Protocols and method: `sparkdash-structured-count-200`, `sparkdash-prose-600`,
  `sparkdash-code-clamp`, `sparkdash-json-catalog`, `tools-omp-v1`, `maths-numeric-v1`,
  `sparkdash-conc-sweep-v1`, `needle-5-50-95-v1`, `ctx-decode-256-v1`, `job-at-depth-v1`,
  `omp-tower-35k-v1`, `hermes-research-app-35k-v1`; recovery family `*-reasoning-recovery-v1`;
  controlled experiment `ctx-bounded-reasoning-control-v1`. Raw SSE streams and reasoning text
  remain private; public isolates preserve numerical reasoning accounting, timing, energy,
  correctness flags and prompt/reproducibility metadata.
