# Hy4.1-Flash on one DGX Spark

Runs Hy4.1-Flash EXLR8 k4 with 4,194,304 tokens of INT4 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the built-in DFly v2.1 drafter. It reads pictures too.

## Run it

You need one NVIDIA DGX Spark (128 GB unified memory), about 175 GB free on the local NVMe drive, and tesserax 0.8.26 or newer.

Keep the weights on the local NVMe disk. Hy4.1-Flash reads its 84 GB lookup tables while it answers, and `reads = "direct"` with a 4 GiB packed cache keeps unified memory pressure low.

The main [README](https://github.com/bertholomus/hy4.1-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 158 GiB (`k4` shards plus lookup tables). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x NVIDIA DGX Spark (GB10, 128 GB), tesserax main a1aa6e4405, 2026-12-29, `no_think` reasoning effort, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 64.1 tok/s |
| One session, prose | 31.5 tok/s |
| One session, structured output | 87.5 tok/s |
| 2 / 4 / 8 sessions, total | 67.5 / 75.5 / 109.0 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 1,488 / 1,725 / 1,693 / 1,627 tok/s |

The run passed all four correctness checks (count to 200, 128K needle lookup, prefix cache reuse, and clean character output).

## Load test and quality

Tested on 2026-12-29 with tesserax main a1aa6e4405 and 4,194,304 tokens of INT4 KV across 8 sessions.

- A 5-minute 2-session soak finished 52 of 52 requests at 68.3 tok/s total with zero errors.
- Across 2,755 memory samples during certification and soak, available memory stayed at least 15.83 GiB with zero swap growth.
- RealMark scored 1,476.6 (Grade A) across 1, 2, and 4 sessions with 48 of 48 probes passing.
- Full BusinessMark (24 tasks x 3 runs, high reasoning) for EXLR8 k4 ran on 1x RTX PRO 6000 (T=0.7, top_k=20, vs this recipe's 0.6 / 40). It scored 98.23% (19 of 24 solved, 68 of 72 passed, 0% hard-fail, speed 33.1, zero API errors).
- BusinessMark Light on 1x DGX Spark scored 95.33% (6 of 6 passed, 707 tool calls, zero API errors).
