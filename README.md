# Hy4.1-Flash recipes for Tessera

<!-- banner:start -->
![Hy4.1-Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Hy4.1-Flash with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 8<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x&nbsp;DGX&nbsp;Spark | [k4](#1x-dgx-spark-hy41-flash-k4) | **64.1** | **109.0** | **1,725** | 1M | 4,194,304&nbsp;int4 |
| 1x&nbsp;RTX&nbsp;PRO&nbsp;6000, 96&nbsp;GB | [bit350](#1x-rtx-pro-6000-96-gb-hy41-flash-bit350) | **259.7** | **435.7** | **5,624** | 1M | 3,145,728&nbsp;int4 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

These recipes need tesserax 0.8.26 or newer (or a build from `kindlingai/tessera` `main` at commit `a1aa6e4405` or later):

```bash
npm install -g @kindlingai/tessera@0.8.26
```

Then copy the command for your hardware. The first start downloads the weights. Keep them on a local NVMe disk, because Hy4.1-Flash reads its 84 GB lookup tables while it answers.

<!-- recipes:start -->
### 1x DGX Spark: Hy4.1-Flash k4

[![Hy4.1-Flash k4 on 1x DGX Spark: 64.1 tok/s for one session, 109.0 tok/s in total for 8 sessions, 1,725 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4.1-flash-exlr8-tessera#9aec5cbcf0ec8d2381f12333d0639f4fb673e4a3 serve
```

Tested: 2026-12-29 with tesserax main a1aa6e4405. 5-minute soak (2 sessions) finished 52 requests with no errors, zero swap growth, and at least 15.83 GiB free. RealMark 1,476.6 (A), BusinessMark Light 95.33% (6 of 6; full 24x3 k4 on 1x RTX PRO 6000: 98.23%, 19 of 24 solved, 0 API errors).

**[Recipe and full results](dgx-spark-1x/)**

### 1x RTX PRO 6000, 96 GB: Hy4.1-Flash bit350

[![Hy4.1-Flash bit350 on 1x RTX PRO 6000, 96 GB: 259.7 tok/s for one session, 435.7 tok/s in total for 8 sessions, 5,624 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4.1-flash-exlr8-tessera#93ea3adff50e7e12936b5b88061361f9d524eee0 serve
```

Tested: 2026-12-27 with tesserax main 8538ed292. 5-minute soak (4 sessions) finished 413 requests with no errors and at least 4.79 GiB of GPU memory free. RealMark 2,950.6 (A-), BusinessMark 98.70% (19 of 24 solved, 0 API errors).

**[Recipe and full results](rtx-pro-6000-1x/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `hy4.1-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "hy4.1-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. Full 24x3 BusinessMark runs used INT4 KV and high reasoning effort (0 API errors, 0% hard-fail across 72 runs each). The EXLR8 k4 24x3 run ran on 1x RTX PRO 6000 (T=0.7, top_k=20, vs the recipe's 0.6 / 40). On 1x DGX Spark, EXLR8 k4 BusinessMark Light scored 95.33% (6 of 6 passed, 707 tool calls, 0 API errors).

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

| Weights | Used on | Loaded weights | KL (BF16 KV) | KL (INT4 KV) | Same next word (INT4 KV) |
|---|---|---|---|---|---|
| **EXLR8 k4** | 1x DGX Spark | 76.5 GiB | 0.1875 | 0.2812 | 85.81% |
| **EXLR8 bit350** | 1x RTX PRO 6000 | 71.0 GiB | 0.2200 | 0.2990 | 85.24% |

Measured on Tessera (64 x 2,048 tokens) against the BF16 model. INT4 KV beats FP8 KV by 0.18 to 0.20 nats. [QuantMark](https://github.com/kindlingai/quantmark) has not scored this model yet.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. k4 means 4 bits per expert weight, and bit350 averages 3.5 bits across experts.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/hy4.1-flash-exlr8](https://huggingface.co/kindlingai/hy4.1-flash-exlr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are Apache-2.0. The model weights use the Tencent Hy License 1.0.
