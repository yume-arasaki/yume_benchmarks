# LingSante 3.1 Flash Agent Bench Grid: real-workload correction

The original grid was measured on 2 December 2026. The versioned client workloads below are separate runs; their exact runtime/response anchors are retained in the normalized receipts. Historical first-response passes do not certify completed agent work.

## Reviewed post

Cruz's LingSante pack in our OMP-shaped run saved a game file, but its first playable block never appeared; the bounded run hit 60 minutes.

Model + setup
LingSante-3.1-Flash-REXL3-SAGE-1.51bpw, pack vcruz305/LingSante-3.1-Flash-REXL3-SAGE-1.51bpw, served through Cruz's forks of ExllamaV3 and TabbyAPI, with local serving integration on one GB10 at TP1. Q4 KV cache, batch 1, thinking off, configured context 262,144. The local recipe is pinned in the reply.

What ran
Two shaped client workloads, one run each. They use a declared relative write/read surface, read-only pwd, ls and cat, plus && chaining and real Exa search. The shell surface stops there: no pipes, head, wc or interpreter execution. Each is a concrete client trace; the full official OMP and Hermes builds were outside this test. Both had 8,192 tokens per response, 24,576 total, 12 calls and a 3,600-second whole-loop budget. The 1,800-second setting covers socket inactivity, and no separate whole-call wall cap applied. First prompts were 35,484 tokens for OMP and 36,134 for Hermes.

OMP: saved file, no opening block
OMP completed seven of eight model calls. The configured deadline stopped the last call before it finished, so that call's token count and speed remain unknown. The whole run lasted 3,603.8 seconds, including probes, against a 3,600-second configured limit; the exact tool-loop wall is unknown. HTML was saved and the start overlay responded. No initial playable block appeared. That single startup blocker stopped downstream drop, collision, scoring, game-over and restart tests. It did not amount to six independent bugs. Five tool actions completed. Two commands were rejected by the declared tool policy; both came from file-inspection attempts outside that surface.

Hermes: four searches, no HTML
Hermes made four real searches across three model calls, using 8,374 completion tokens. Its third call hit the 8,192-token length cap. No HTML was saved. The actual tool loop ran 2,970.6 seconds, or 49.5 minutes. It completed five tool actions. See the report for calls and query anchors.

Old grid, separate context
The original grid remains separate: 44 cells, 291 observations, 12 targets across four retrieval requests. Short structured and code caps limited output. Concurrency recorded 255/255 wire completions, 0/255 all-check passes and 31/255 semantic-subcheck passes. The 4k OMP baseline is separate as well.

What the two runs show
These are single bounded runs in a confined tool environment. They establish what arrived within these budgets; they do not establish general model inability or a cause attributable to quantization. Hermes has no app behavior verdict because no HTML was delivered.

Post SHA-256: `f0738bacc82201ce0d739a162523f7ab39d58cd0c526c47ab32a6c5a3920b761`.

## Three opening options

1. Cruz's LingSante pack in our OMP-shaped run saved a game file, but its first playable block never appeared; the bounded run hit 60 minutes.

2. Cruz's LingSante pack in our Hermes-shaped run made four real searches and spent 49.5 minutes in its tool loop, then saved no HTML; the research never became a page.

3. Two ~35k-context runs with Cruz's LingSante pack: one saved game page, no delivered working apps within the declared budgets.

## Recipe and sources

Pack: https://huggingface.co/vcruz305/LingSante-3.1-Flash-REXL3-SAGE-1.51bpw (revision 4b18ced32ba3de0194acb0f26b82b96f82f34030). Engine: https://github.com/vcruz305/exllamav3 (revision c702887ba7be368e1714339dd755a7c3c9b263d5). Server: https://github.com/vcruz305/tabbyAPI (revision a2898191eed710b55066d699ce829a976b4b3272). Local integration recipe SHA-256: 7a827bd1e18ed7988b02b11f2339443a74a81991a337dc9cfb846d27b335da37. Report and receipt destination: https://github.com/yume-arasaki/yume_benchmarks/blob/main/reports/2026-12-02-lingsante31-agent-grid.md. Research URLs are provider-returned; no full-page reads.

## Coverage

Original canonical grid: 44 cells / 291 request observations. Current extension: two n=1 client workloads, with model calls counted separately. One earlier 4k-response OMP budget baseline is preserved separately. Harness-invalidated and operator-interrupted attempts are excluded from model verdicts.

## Corrected single-scene video

[18-second benchmark console](../assets/2026-12-02-lingsante31-agent-grid/client-completion-revision/agent-grid-single-scene.mp4)

## OMP: actual bounded workload

Outcome: `measured_deadline`. Application completed: `false`. n=1.

Limits: 8,192 tokens/response; 24,576 total completion-token budget; 12 calls; configured 3,600-second whole-loop deadline. The 1,800-second urllib setting is a socket/inactivity timeout, not a separate whole-call wall timer.

| First prompt tokens | Completed calls | Attempted calls | Known completed-prefix output tokens | All-call output tokens | Task-loop wall s | Whole-run wall s (includes probes) |
| --- | --- | --- | --- | --- | --- | --- |
| 35484 | 7 | 8 | 10837 | UNKNOWN | UNKNOWN | 3603.833 |

### Completed model-call clocks

Reported columns are server usage fields. Wire columns are independently recomputed. A buffered native call may have no measurable content window.

| Call | Prompt | Cached | Output | Reported prefill s | Reported generate s | Reported prefill tok/s | Reported generate tok/s | Wire wall s | Wire TTFT s | Wire decode tok/s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 35484 | 0 | 33 | 152.78 | 2.06 | 232.26 | 16.0 | 154.978 | 153.044 | UNKNOWN |
| 2 | 35689 | 0 | 5411 | 665.77 | 335.95 | 53.61 | 16.11 | 1001.855 | 1001.852 | UNKNOWN |
| 3 | 46853 | 0 | 29 | 214.1 | 1.83 | 218.84 | 15.85 | 216.063 | 216.058 | UNKNOWN |
| 4 | 47018 | 0 | 15 | 214.32 | 0.95 | 219.38 | 15.8 | 215.47 | 215.386 | UNKNOWN |
| 5 | 47189 | 0 | 17 | 215.56 | 1.07 | 218.91 | 15.83 | 216.824 | 216.817 | UNKNOWN |
| 6 | 47348 | 0 | 15 | 216.2 | 0.95 | 219.0 | 15.73 | 217.351 | 217.351 | UNKNOWN |
| 7 | 58646 | 0 | 5317 | 1158.5 | 337.79 | 50.62 | 15.74 | 1496.505 | 278.593 | UNKNOWN |

### Tool and artifact outcome

5 completed tool actions; 2 declared policy rejections; 0 execution errors. Declared confined shaped-client tools: relative write/read; readonly pwd, ls, cat and &&; no pipe/head/wc/interpreter execution. Not the full official OMP/Hermes client.

Final attempted call was censored in flight by the configured whole-loop deadline. Its prompt/output usage, TTFT and decode rate remain UNKNOWN. The completed-prefix token sum is not total task output. Raw producer admission remains false; the separately pinned bounded-outcome verifier establishes this censored event. Partial-call elapsed capture: 80.907 s, not a completed-call decode measurement.

Derived first-write request clock: {"emitting_model_call": 2, "file_emitting_model_call_wire_wall_seconds": 1001.8551363339648, "serial_model_wire_wall_through_write_call_seconds": 1156.832866834011, "formula": "sum(independent_wire.wall_seconds for complete serial model calls 1..emitting_model_call)", "scope": "Derived sum of serial model request spans through the first successful HTML write. Excludes tool work, orchestration gaps, runtime probes and later calls. Not exact artifact-ready elapsed time, whole-task wall or time to a working app."}

[Exact unedited generated HTML](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/apps/omp/index.html), SHA-256 `edf2fa8a13af090b973b4d1f30cb0c7e671aefbd79f90b7c0a20c60a2e5b3c4c`. A saved file is distinct from a working app.

Browser verdict: `failed`. No initial playable block was observed. Start overlay transitioned; downstream drop/collision/scoring/game-over/restart tests were blocked. Six false required-check flags are not six independent failures.

[Browser observation 1](../assets/2026-12-02-lingsante31-agent-grid/client-completion-revision/omp/00-00-start-screen.png)

[Browser observation 2](../assets/2026-12-02-lingsante31-agent-grid/client-completion-revision/omp/01-01-after-start.png)

[Browser observation 3](../assets/2026-12-02-lingsante31-agent-grid/client-completion-revision/omp/02-02-after-pointer-drop.png)

[Browser observation 4](../assets/2026-12-02-lingsante31-agent-grid/client-completion-revision/omp/03-03-after-controls.png)

[Browser observation 5](../assets/2026-12-02-lingsante31-agent-grid/client-completion-revision/omp/04-04-after-restart.png)

## HERMES: actual bounded workload

Outcome: `measured_cap_limited`. Application completed: `false`. n=1.

Limits: 8,192 tokens/response; 24,576 total completion-token budget; 12 calls; configured 3,600-second whole-loop deadline. The 1,800-second urllib setting is a socket/inactivity timeout, not a separate whole-call wall timer.

| First prompt tokens | Completed calls | Attempted calls | Known completed-prefix output tokens | All-call output tokens | Task-loop wall s | Whole-run wall s (includes probes) |
| --- | --- | --- | --- | --- | --- | --- |
| 36134 | 3 | 3 | 8374 | 8374 | 2970.571 | 2972.001 |

### Completed model-call clocks

Reported columns are server usage fields. Wire columns are independently recomputed. A buffered native call may have no measurable content window.

| Call | Prompt | Cached | Output | Reported prefill s | Reported generate s | Reported prefill tok/s | Reported generate tok/s | Wire wall s | Wire TTFT s | Wire decode tok/s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 36134 | 0 | 85 | 155.75 | 5.31 | 232.0 | 16.02 | 161.183 | 155.98 | UNKNOWN |
| 2 | 54066 | 0 | 97 | 259.79 | 6.18 | 208.11 | 15.71 | 266.382 | 260.315 | UNKNOWN |
| 3 | 74089 | 0 | 8192 | 2007.3 | 528.22 | 36.91 | 15.51 | 2535.767 | 379.579 | UNKNOWN |

### Tool and artifact outcome

5 completed tool actions; 0 declared policy rejections; 0 execution errors. Declared confined shaped-client tools: relative write/read; readonly pwd, ls, cat and &&; no pipe/head/wc/interpreter execution. Not the full official OMP/Hermes client.

Application browser behavior was not verified for this outcome.

### Research source anchors

Provider-returned search results only; no independent full-page reading is claimed.

Query: FSRS spaced repetition algorithm vs SM-2 forgetting curve review scheduling

Raw provider response SHA-256: `ebf8a4eb4245b1587e6e709dad59c4018cac722b15b9f1c9b69b48a61028774f`.

- https://docs.ankiweb.net/faqs/what-spaced-repetition-algorithm
- https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm/259410b810c39a3bd46f5a2f96e89a4110246813
- https://memori.study/learn/fsrs-vs-sm2
- https://koiswarm.com/blog/sm2-versus-fsrs
- https://www.taalhammer.com/how-fsrs-works/

Query: FSRS4anki FSRS-lite parameters stability retrievability rating schedule

Raw provider response SHA-256: `6203ff273d91ceb2d905e772de11a1286ae3159311bb207b02f3af1d53a1e768`.

- https://github.com/open-spaced-repetition/fsrs4anki/wiki/How-does-the-scheduler-work%3F
- https://github.com/open-spaced-repetition/fsrs4anki/
- https://github.com/open-spaced-repetition/fsrs4anki/blob/main/docs/tutorial.md
- https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm/e2c81d7795cc6ac418c79fc3ede494c36a8651a2
- https://deepwiki.com/open-spaced-repetition/fsrs4anki/5-technical-documentation

Query: flashcard app import Anki deck CSV JSON format offline localStorage export

Raw provider response SHA-256: `726221a2245f7178fcd1b68e21b31f641fa316c2b356225e6cb0c749753028dd`.

- https://github.com/Apicad/flashdesk
- https://github.com/kazepoy/flashcard
- https://flashcards.gg/guides/import-anki-deck
- https://community.obsidian.md/plugins/flashcard
- https://fulinlabs.com/projects/flashcard/specification/

Query: FSRS-lite simplified implementation initial stability w0 w1 w2 w3 difficulty update formula

Raw provider response SHA-256: `455f12ca58a5609c0ec3d30b98964f52d408c6e661468ec8933a77f971647b45`.

- https://github.com/open-spaced-repetition/fsrs-simplified-optimization/blob/main/one-step-BP.ipynb
- https://borretti.me/article/implementing-fsrs-in-100-lines
- https://github.com/open-spaced-repetition/fsrs-optimizer/blob/main/src/fsrs_optimizer/fsrs_optimizer.py
- https://github.com/open-spaced-repetition/ts-fsrs/blob/7479e74cf555d7dccb31c5693c431ab7d639ad55/packages/fsrs/src/algorithm.ts
- https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-Algorithm

### Research payload method

The frozen Exa bridge returned normalized search results alongside the raw provider JSON, duplicating returned excerpts in the model context. Search tool messages were 28730-31786 UTF-8 bytes each. Actual prompt usage across the three model calls was 36,134, 54,066, 74,089 tokens. These are the declared shaped harness's payloads and timings; they do not establish native Hermes payload/latency equivalence or a causal prefill effect. Public research records contain query, URL and raw-response SHA-256 anchors without copied highlights.

## Separate 4k OMP budget baseline

Here, 4k means a 4,096-token response cap with approximately 35k pre-turn context. It does not mean a 4k context-depth test.

Protocol `omp-real-workload-35k-v2`: 2 completed calls, 4128 output tokens, task-loop wall 895.83 s. Outcome: cap-limited; no completed app. Its internal truncated write buffer is diagnostic text, not a recovered or tested app. This differs in protocol/budget from the final v4 extension.

## Original-grid receipts

The original 44-cell/291-observation report is preserved at [its immutable pre-correction commit](https://github.com/yume-arasaki/yume_benchmarks/blob/8c919bd60b16e8a177f87030e210b000c22cbf9e/reports/2026-12-02-lingsante31-agent-grid.md). Its OMP/Hermes first-response scope is historical; current workload outcomes are above.

## Portable verification anchors

[Normalized evidence](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/evidence.json) · [Exact post](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/post.txt) · [Hook options](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/hook-options.json) · [Source reply](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/sources-reply.txt) · [Fresh technical DD](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/technical-dd.json) · [Fresh Hamster audit](../data/2026-12-02-lingsante31-agent-grid/client-completion-revision/hamster-audit.json).

Portable records retain source SHA-256 anchors while omitting private paths, raw provider highlights and hidden generation buffers. Screenshots and generated HTML are copied byte-for-byte from the actual artifact-specific checks. No automated social publication or canonical election.
