# Hy4.1-Flash recipes for Tessera

<!-- banner:start -->
<!-- banner:end -->

Tested settings for running Hy4.1-Flash with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
<!-- speeds:end -->

## Run a recipe

These recipes need tesserax 0.8.26 or newer (or a build from `kindlingai/tessera` `main` at commit `0b86c43951e7` or later):

```bash
npm install -g @kindlingai/tessera@0.8.26
```

Then copy the command for your hardware. The first start downloads the weights. Keep them on a local NVMe disk, because Hy4.1-Flash reads its 84 GB lookup tables while it answers.

<!-- recipes:start -->
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `hy4.1-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "hy4.1-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
<!-- quality:end -->

<!-- weights:start -->
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/hy4.1-flash-exlr8](https://huggingface.co/kindlingai/hy4.1-flash-exlr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are Apache-2.0. The model weights use the Tencent Hy License 1.0.
