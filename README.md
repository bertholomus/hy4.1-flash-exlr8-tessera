# Hy4.1-Flash on one RTX PRO 6000

Runs Hy4.1-Flash EXLR8 bit350 with 3,145,728 tokens of INT4 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the built-in DFly v2.1 drafter. It reads pictures too.

## Run it

You need one RTX PRO 6000 (96 GB), about 270 GB free on a fast local NVMe disk, the NVIDIA CUDA toolkit, and tesserax 0.8.26 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

Keep the weights on a local NVMe disk. Hy4.1-Flash reads its 84 GB lookup tables while it answers.

The main [README](https://github.com/bertholomus/hy4.1-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads about 251 GiB (`bit350` mixed shards plus lookup tables). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

RTX PRO 6000 Blackwell Max-Q, tesserax main 8538ed292, 2026-12-27, `no_think` reasoning effort, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 259.7 tok/s |
| One session, prose | 114.2 tok/s |
| One session, structured output | 357.6 tok/s |
| 2 / 4 / 8 sessions, total | 261.8 / 300.1 / 435.7 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 5,025 / 5,624 / 5,566 / 5,152 tok/s |

The run passed all four correctness checks (count to 200, 128K needle lookup, prefix cache reuse, and clean character output).

## Load test and quality

Tested on 2026-12-27 with tesserax main 8538ed292 and 3,145,728 tokens of INT4 KV across 8 sessions.

- A 5-minute 4-session soak finished 413 of 413 requests at 351.9 tok/s total with zero errors and no memory leak.
- Peak GPU memory was 92,984 MiB (at least 4.79 GiB free of 95.59 GiB).
- RealMark scored 2,950.6 (Grade A-) across 1, 2, and 4 sessions with 48 of 48 probes passing.
- Full BusinessMark (24 tasks x 3 runs, high reasoning) scored 98.70% quality with 19 of 24 tasks solved, 68 of 72 runs passed, and zero API errors.
- Coding agent tests passed 33 of 33 raw tasks and 77 of 77 core tasks. Vision smoke passed 3 of 3.
