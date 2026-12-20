# china-model-router

A free Agent Skill that picks a Chinese LLM API (DeepSeek, Qwen, Kimi, GLM, MiniMax, Doubao, Hunyuan, ERNIE, StepFun, MiMo) by **real workload cost** — cache price, context, promos, rate-limit tiers — not headline input price.

Headline prices lie. For an agent loop (10M input tokens at 80% cache + 2M output), the cheapest list prices in our Dec 15, 2026 snapshot work out to:

| Model | Agent-profile cost |
|---|---|
| Qwen3.7-Flash | $0.37  |
| Doubao Seed 2.0 Mini | $0.70 |
| Hunyuan Hy4 Flash | $0.73 |

Cache reads at $0.003–0.006 per 1M tokens are what make repeated context nearly free. Full 23-model table: [`models-2026-12-15.csv`](models-2026-12-15.csv) (vendor list prices checked Dec 11–15, 2026; promos expire — re-check before committing spend).

## Install

```bash
npx skills add chinamodelwire/china-model-router
```

Or copy [`SKILL.md`](SKILL.md) into your agent's skills directory (Claude Code, Codex, Cursor, etc.).

## What it does

- Asks task type, monthly tokens, cache-hit rate, quality tier, overseas-access needs
- Filters by context and tier first — never recommends a flash model for flagship reasoning
- Shows the math for a 3-model shortlist plus a ship/skip line
- Flags traps: expiring promos, retiring model lines, silent model swaps behind the same API name, off-peak windows, top-up-gated rate limits

No measured latency or quality scores are claimed — this is a pricing snapshot, not a benchmark.

## Paid layer

**China Model Wire** pricing is one-time — no subscription:

- **$15 one-time — one-page deployment brief**: a one-page brief for deploying a Chinese model API, with ship/skip verdicts and cost tables → [sample issue](https://chinamodelwire.substack.com/p/china-model-wire-free-sample-issue?utm_source=github&utm_medium=skill&utm_campaign=intent15)
- **$29 one-time — version-diff data**: version-diff data on Chinese model APIs → [register interest](https://chinamodelwire.substack.com/?utm_source=github&utm_medium=skill&utm_campaign=intent29)

Or open an issue with the **paid-intent** template and pick one.

## License

MIT. Data snapshot is vendor public list prices; verify current pricing with each provider.
