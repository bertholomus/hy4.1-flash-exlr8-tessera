# Hy4.1-Flash on one DGX Spark

Runs Hy4.1-Flash EXLR8 k4p5 with 2,621,440 tokens of INT4 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the built-in DFly v2.1 drafter. It reads pictures too.

## Run it

You need one NVIDIA DGX Spark (128 GB unified memory), about 190 GB free on the local NVMe drive, and tesserax 0.8.26 or newer.

Keep the weights on the local NVMe disk. Hy4.1-Flash reads its 84 GB lookup tables while it answers, and `reads = "direct"` avoids page-cache pressure on unified memory.

The main [README](https://github.com/bertholomus/hy4.1-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 173 GiB (`k4p5` shards plus lookup tables). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x NVIDIA DGX Spark (GB10, 128 GB), tesserax main e13fca0a2, 2026-12-27, `no_think` reasoning effort, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 53.1 tok/s |
| One session, prose | 25.6 tok/s |
| One session, structured output | 72.5 tok/s |
| 2 / 4 / 8 sessions, total | 52.5 / 63.8 / 91.2 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 1,497 / 1,586 / 1,571 / 1,517 tok/s |

The run passed all four correctness checks (count to 200, 128K needle lookup, prefix cache reuse, and clean character output).

## Load test and quality

Tested on 2026-12-27 with tesserax main e13fca0a2 and 2,621,440 tokens of INT4 KV across 8 sessions.

- A 5-minute 2-session soak finished 44 of 44 requests at 54.0 tok/s total with zero errors.
- Across 2,752 memory samples during certification and soak, available memory stayed at least 3.26 GiB with zero swap growth.
- RealMark scored 1,296.7 (Grade A-) across 1, 2, and 4 sessions with 48 of 48 probes passing.
- BusinessMark Light (6 tasks, high reasoning) scored 98.55% with 6 of 6 passed, 682 tool calls, and zero API errors.
