# Qwen4-35B-A3B W4A16-G128 on 2× Intel Arc Pro B70 — xenithium-bench reports

Pristine `xenithium-bench` reports for the Qwen4-35B-A3B W4A16-G128 lane on `b70-175`, plus the
control run that shows what two drafter settings are worth.

Every run below was captured **on the device under test**: the client ran on `b70-175` against
`127.0.0.1:8000`, so the hardware in each report's metadata is the DUT's own (2× Arc Pro B70,
32 GB, PCI `0000:03:00.0` and `0000:08:00.0`). A green banner marks each report accordingly.

- Engine: xenithium, `dev/rc` build `283696d`, oneAPI 2026.2.1
- Checkpoint: [`chwar102145/Qwen4-35B-A3B-W4A16-G128-AutoRound`](https://huggingface.co/chwar102145/Qwen4-35B-A3B-W4A16-G128-AutoRound)
  — int4 g128 symmetric on the routed experts only; PLE, trunk, vision and MTP left BF16
- Draft: [`RadixArk/Qwen4-35B-A3B-Dflash2`](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2)
- Serving: 8 slots × 262,144 context, 2,097,152-token KV pool, `int8-v4` KV, TP 2
- Suite: `--suite standard`, seed 1, sampling T 0.70 / top-p 0.95 / top-k 20, corpus engine v4 `13373ca1b8581df7`

## Results

| run | config | headline decode | agentic mix | quality |
|---|---|--:|--:|--:|
| [`20261207-072119`](runs/20261207-072119-qwen4-chwar-175/report.html) | drafter defaults (`stream-mean`, seg rows 16) | 345 tok/s | 338 tok/s | 34/34 |
| [`20261207-090300`](runs/20261207-090300-qwen4-chwar-tuned-175/report.html) | `attention-input` + seg rows 8 | **441 tok/s** | 414 tok/s | 34/34 |
| [`20261207-091310`](runs/20261207-091310-qwen4-chwar-tuned-175-run2/report.html) | same, repeat | **457 tok/s** | 438 tok/s | 34/34 |

Two samples of the tuned config: **441** and **457 tok/s**, median **449**, spread **3.5 %**. The
441 figure alone would understate it; the 345 run is the control, captured on the same box, same
suite and same checkpoint, differing only in the two drafter settings.

### What the two settings are worth

Same 1,200-token greedy probe (chat / maths / code prompts), measured separately:

| config | tok/s | tokens per step |
|---|--:|--:|
| `stream-mean` tap, `XEN_SEG_ROWS=16` (engine defaults) | 309.7 | 2.66 |
| `XEN_SEG_ROWS=8` only | 314.6 | ~2.70 |
| `XEN_DRAFTER_FEATURE=attention-input` only | 404.2 | ~3.31 |
| both | 447.2 / 422.5 | ~3.66 |

`XEN_SEG_ROWS=8` is the documented value for an 8-token block drafter, which is what this draft is
(`block_size: 8`). `attention-input` is the tap such a drafter was trained against.

**These change speed only.** KL against the official FP8 checkpoint is bit-identical before and after
(0.018729 mean, ppl 2.1552 against a reference 2.1508, top-1 95.35 % over 118,784 positions), and the
quality section is 34/34 in all three runs.

## Headline run in detail (`20261207-090300`)

Single-stream decode by category:

| category | decode tok/s | TTFT ms | tok/update |
|---|--:|--:|--:|
| chat | 311 | 25.9 | 2.37 |
| code | 415 | 26.1 | 3.56 |
| reasoning | 414 | 25.2 | 3.46 |
| maths | 646 | 24.9 | 5.56 |
| prose | 300 | 23.9 | 2.37 |
| json | 574 | 28.5 | 4.93 |
| edit | 539 | 31.6 | 4.65 |
| summary | 487 | 31.2 | 4.11 |

Concurrency (closed loop, total across streams):

| streams | total tok/s | decode per stream | median TTFT ms | tok/J |
|--:|--:|--:|--:|--:|
| 1 | 381 | 375 | 25.3 | 0.99 |
| 2 | 582 | 351 | 53.4 | 1.42 |
| 4 | 847 | 240 | 60.3 | 1.95 |
| 8 | 1,012 | 146 | 86.9 | 2.30 |
| 16 | 1,105 | 155 | 2,645 | 2.48 |

Prefill by depth (prefix cache defeated): 10,051 tok/s at 2 K, 9,188 at 8 K, 9,310 at 32 K, 9,107 at
64 K, 8,778 at 128 K.

Decode at depth: 307 tok/s at 32 K, 310 tok/s at 109 K.

Power: 377 W mean at the headline, 1.07 tok/J.

## Reproducing

```bash
# lane
SERVE_ENV=$HOME/Xenithium/models/qwen4-w4a16-g128.env setsid --fork scripts/start-server.sh

# bench, on the DUT
XEN_BENCH_ID=b70-175 ./build/xenithium-bench run --suite standard --name qwen4-w4a16-g128
```

The serving preset and the full recipe — including the drafter tuning, the quality measurements
against FP8, and four deployment gotchas — live in
[`munikor/Xenithium@recipe/qwen4-w4a16-g128`](https://github.com/munikor/Xenithium/tree/recipe/qwen4-w4a16-g128)
(`docs/qwen4-w4a16-g128.md`).

## Notes on method

- Reports are the harness's own output, byte-for-byte, with one addition: a banner element naming the
  DUT. No number, chart or metadata field was edited.
- The 345 run and the 441/457 runs differ **only** in `XEN_DRAFTER_FEATURE` and `XEN_SEG_ROWS`; the
  checkpoint, context, slots, KV format and suite are identical.
- Concurrency and single-stream decode are separate claims, not to be collapsed into one score.
  `tokens per update` is quoted wherever a drafter is in the recipe, since it is the honest measure of
  whether speculative decoding is doing anything.
- Power and efficiency come from the engine's own telemetry during each run.
