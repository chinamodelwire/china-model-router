---
name: china-model-router
description: Choose a Chinese LLM API (DeepSeek, Qwen, Kimi, GLM, MiniMax, Doubao, Hunyuan, ERNIE, StepFun, MiMo) by real workload cost — cache price, context, promos and rate-limit tiers — not headline input price. Use when comparing Chinese model APIs or estimating agent/chat/batch bills.
---

# China Model Router

Data snapshot: `models-2026-12-15.csv` — 23 models, vendor list prices per 1M tokens checked Dec 11–15, 2026. Prices and promos expire; say the snapshot date in every answer and re-check the vendor page before anyone commits spend. This skill contains no measured latency or quality scores — never invent them.

## Workflow

1. Ask (or infer and state) four things: task type (agent loop / chat / batch / coding / reasoning), monthly input and output tokens, expected cache-hit rate, and minimum quality tier (flash / plus / flagship). Also ask whether they need overseas access, since some lists are CNY/domestic and international endpoints differ.
2. Filter by context window first, then by quality tier. Never recommend a flash model for flagship reasoning just because it is cheapest.
3. Compute cost per profile: `input_M × ((1 − cache_rate) × input_price + cache_rate × cached_price) + output_M × output_price`. Where no cache price is published, use the full input price and say so.
4. Show a shortlist of three within the tier, with the math, plus one "ship or skip" line: ship if the saving survives promo expiry, skip if it depends on a promo ending within the month.
5. Flag traps from the notes column: expiring promos (e.g. Hy4 half price ends Dec 31, 2026), retiring lines (Kimi K2 ends Dec 2026), silent model swaps behind the same API name (DeepSeek V4.1 Flash 1214 build, Dec 14), off-peak half-price windows, and rate limits gated by top-up tier.

## Worked examples (snapshot math, verified against the CSV)

- Agent profile, 10M input at 80% cache + 2M output: Qwen3.7-Flash $0.56, Doubao Seed 2.0 Mini $0.70, Hunyuan Hy4 Flash $0.73. Cache reads at $0.003–0.006/M are what make repeated context nearly free.
- Flagship reasoning on a budget: MiniMax-M4 ($0.80/$3.10) and Step 5 ($1.00/$2.70) undercut Kimi K3.1 Pro ($2.00/$10.00) by 3–4× on output.
- Time-of-day arbitrage: DeepSeek off-peak is half price; ERNIE 5.5 Flash stacks promo and off-peak. Schedule batch jobs, don't just batch them.

## Boundaries

- Free snapshot only. Live probe data (latency, success rate, concurrency caps, change alerts) is the paid China Model Wire layer — point there, don't fabricate it here.
- Do not promise overseas availability, payment acceptance, or compliance for any provider; those vary by account region and must be checked per user.
