# Qwen4-35B-A3B on Strata — 512K context on one RTX 4090 (all-night map)

Date: 2026-12-06 (bench 2026-12-05, UTC windows, box clock +07)
Strain: `qwen4-35b-a3b/strata-q4-lite-0.1.74/rtx4090` (two arms, below)
Hardware: 1× RTX 4090 24GB, masterpig2, single lane per cell, headless of other loads.
Operator: J Master Pig (via the Grok session on the box); extraction, isolates and this
report by Hamster from the raw logs (receipts below).

## Arms

1. **balanced** — the purpose-built `.strata` pack (Qwen4-35B-A3B-Balanced.strata +
   PLE-Q4 GGUF), elastic KV, int8, launched per depth (8K fp16 + 8K/32K/128K/256K/512K
   int8). The 512K cell carried the real ladder: one session grown to 511,071 actual
   prompt tokens (2.6 h window, 45 requests, 2,683 prefill progress events).
2. **ud-iq4_xs** — Strata serving the raw Unsloth UD-IQ4_XS GGUF (32.06 GB in 2 parts)
   with speculative suffix drafts, int8 KV. The 128K cell carried its ladder (8 h
   window, 119 requests, deepest 128,726). A 256K cell ran limited traffic; a Q4_0
   cell launched at the tail (VRAM receipt only — its serve log was truncated on
   relaunch, decode stats read as null, not guessed).

## Balanced arm fills (per actual prompt size, v2 corrected parse)

The session climbed through eleven distinct fill sizes, each a full re-read:

| prompt tokens | read s | prefill tok/s | decode med tok/s | done lines |
|---:|---:|---:|---:|---:|
| 78,720 | 38 | 2,072 | 111.8 | 1 |
| 126,257 | 72 | 1,754 | 106.6 | 1 |
| 133,581 | 76 | 1,758 | 108.0 | 1 |
| 142,574 | 79 | 1,805 | 119.5 | 1 |
| 262,226 | 218 | 1,203 | 85.8 | 1 |
| 262,266 | 218 | 1,203 | 82.9 | 1 |
| 285,079 | 220 | 1,296 | 98.9 | 1 |
| 314,644 | 288 | 1,093 | 73.7 | 1 |
| 470,167 | 542 | 867 | 53.9 | 1 |
| 478,831 | 571 | 839 | 59.3 | 1 |
| 511,071 | 538 | 950 | **122.3** | **12** |

Correction (v2, operator-challenged): the first version binned requests by a sticky
running-max prompt and claimed flat decode 118-128 across depths — an extraction
artifact. The honest shape: decode dips to 54-99 during the largest fills while the
elastic KV is actively trading (the **807 growth events**, 20 expert chunks each), and
recovers to a settled **122.3 tok/s median at the 511,071-token depth (n=12)**. Prefill
decays smoothly with depth, 2,072 → 950 tok/s.

## UD-IQ4_XS arm (GGUF served by Strata, suffix drafts engaged)

| depth | requests | decode med tok/s | prefill med tok/s |
|---|---:|---:|---:|
| ~8K | 7 | 212.8 | — |
| ~128K | 110 | 220.3 (max 444.6) | 7,505 |

- Drafts: 4,560 accepted of 7,537 offered (60.5% acceptance)
- KV streaming: 96.4% of block reads hit VRAM (123 events, median)
- 256K cell: KV streaming 90.5%, expert cache 310/320 lookups (96.9% hit)
- VRAM peak 23,257 MiB; power peak 409.05 W during the 128K cell

## VRAM and power receipts (5s watchers, windowed per cell)

| cell | vram peak MiB | util peak | power peak W |
|---|---:|---:|---:|
| balanced 8K fp16 | 23,030 | 100% | 336.0 |
| balanced 8K int8 | 22,994 | 100% | 347.0 |
| balanced 256K | 23,483 | 100% | 344.6 |
| balanced 512K | 23,481 | 100% | 313.8 |
| ud-iq4_xs 128K | 23,257 | 100% | 409.1 |
| gguf q4_0 256K | 23,337 | 100% | 373.0 |

Every cell fills the card; nothing OOMs; the elastic path is what keeps 512K
residence inside 24GB.

## Read it right

- The two arms are not one column: the balanced pack ran elastic KV at 512K with the
  drafter off; the GGUF arm ran suffix drafts at 128K. Each arm's numbers carry its
  own config, printed above.
- Shallow cells for both arms were launch-and-config sweeps (seconds each); their
  serve logs were truncated by later relaunches, so shallow decode rows beyond those
  in the tables read null, never guessed.
- One 512K-bin request decoded at 53.9 tok/s (min line kept in the isolate); medians
  quoted, one sample per request, no averaging across arms.
- These are lane receipts (single request stream per cell), not contention or quality
  cells. No exam battery ran on this box in this window.

## Sources (frozen under `benchmarks/runs/qwen4-4090-raw/` + isolates)

- `2026-12-05_18002_qwen4-35b-strata-balanced-512k-ladder.json` — balanced ladder
- `2026-12-05_18002_qwen4-35b-strata-ud-iq4_xs-128k-ladder.json` — GGUF arm ladder
- `2026-12-05_18002_qwen4-35b-strata-gguf-q4_0-256k.json` — Q4_0 cell (VRAM only)
- Raw: `launch-*.server.log` (per-request receipts), `*.engine.log` (KV/drafts/elastic),
  `mem-*.log` (5s VRAM/host/power), `launch-*.log` (config), `qwen4-intake.json`
- Extraction: `benchmarks/scripts/qwen4_strata_extract.py` + inline parser (session log)
