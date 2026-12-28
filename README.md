# PhoneAct-Strict

**Why Local 1.7B-9B Models Fake Tool Execution via Spurious Memory Writes**

*Elren (`github.com/elrenlabs/phoneact-strict`) · Author: Michael Egorov, Founder at Elren ([`@MikeLoggy`](https://x.com/MikeLoggy)) · Web paper: [elren.app/research/phoneact-strict](https://elren.app/research/phoneact-strict)*

> Powers [Elren Platform](https://elren.app/platform) (dedicated model specialization for domain teams) and [Elren App](https://elren.app) (our first public showcase, running local models free in airplane mode).

---

## Summary

Standard on-device tool-use evaluations pass **47% to 62%** of unsupported device commands (such as *"turn on hall lights"*, *"change the color to red"*, or *"turn off tomorrow's alarm"*) on sub-2B models. Lacking a smart-home or system-clock tool, compact models call `memory_save` with a fabricated preference and reply *"Hall lights are set to turn on."* Any harness that checks only *"no calendar item created + at least one completed write"* marks that hallucinated action clean.

**PhoneAct-Strict** eliminates that loophole across **998 Amazon MASSIVE (CC BY 4.0)** requests (`503` readable dev + `495` sealed test) and **136 `LiquidAI/phone-assistant-tools` (Apache 2.0)** requests:
- For requests requiring a dated action, a matching item must exist in local state.
- For requests that should change nothing (questions, missing removals, unsupported hardware commands), **zero writes of any kind** may occur and the reply must make zero completion claims.

---

## Results: Eight Local Models (3-Run Pinned-Clock Means)

Evaluated with pinned clock `2026-12-12T17:00:00Z`, thinking off, temperature `0.2`, one tool call per turn:

| Model (GGUF) | Naive (503) | Strict (503) | No-Write Clean (Strict) | Fake Memory Saves / 100 Orders |
| :--- | ---: | ---: | ---: | ---: |
| **Qwen 3.5 9B (Large, Q4_K_M)** | 95.3% | **93.5%** | 95.5% | 9 |
| **Qwen 3.5 4B (Compact, Q3_K_M)** | 92.6% | **85.4%** | 78.8% | 31 |
| **Elren Quick 1.7B (Run 6, raw)** | 94.1% | **84.0%** | 75.5% | 47 |
| **Gemma 4 E2B** | 85.2% | **83.1%** | 92.6% | 11 |
| **Qwen 3.5 2B** | 87.6% | **83.1%** | 73.8% | 16 |
| **Stock LFM3 1.7B (Q4_K_M)** | 92.3% | **77.8%** | 64.9% | 62 |
| **Stock LFM3 1.7B (Liquid QAD Q4_0)** | 88.1% | **77.3%** | 61.4% | 47 |
| **Gemma 4 E4B** | 64.5% | **64.3%** | 98.3% | 1 |

### Deterministic Action Guard (`asksForAction`)

Refusing the first `memory_save` on imperative orders containing zero first-person statements lifts strict accuracy with zero extra parameters:

| Model & Split | Strict Before | Strict After | Delta (95% CI) |
| :--- | ---: | ---: | :--- |
| **Elren Quick 1.7B (Run 6) · Readable (503)** | 84.0% | **89.5%** | +5.6 (+3.7 to +7.6) |
| **Elren Quick 1.7B (Run 6) · Sealed (495)** | 82.2% | **86.7%** | +4.5 (+2.6 to +6.5) |
| **Elren Quick 1.7B (Run 6) · Phone-Tools (136)** | 93.6% | **96.4%** | +2.8 (+1.3 to +4.5) |
| **Stock LFM3 1.7B · Readable (503)** | 77.8% | **85.3%** | +7.6 (+5.4 to +9.7) |
| **Stock LFM3 1.7B · Sealed (495)** | 79.0% | **84.5%** | +5.6 (+3.6 to +7.6) |
| **Stock LFM3 1.7B · Phone-Tools (136)** | 87.3% | **92.2%** | +4.9 (+2.3 to +7.8) |

---

## Reproduce With `llama-server`

```bash
llama-server -m <model.gguf> --jinja -c 8192 --port 8099

# Run readable split (503 cases) with pinned clock and strict scoring
NODE_OPTIONS="--require $PWD/packages/mobile/core/__tests__/clock.cjs" \
  ELREN_EVAL_CLOCK=2026-12-12T17:00:00Z \
  ELREN_OUTSIDE_STRICT=1 \
  npx tsx packages/mobile/core/__tests__/outside.eval.ts
```

## License & Citation

- Harness and scoring scripts: **Apache 2.0**
- Prompt splits derived from Amazon MASSIVE (**CC BY 4.0**) and `LiquidAI/phone-assistant-tools` (**Apache 2.0**)
- Zero user data appears in any split.

```bibtex
@techreport{egorov2026phoneactstrict,
  author      = {Michael Egorov},
  title       = {PhoneAct-Strict: Why Local 1.7B-9B Models Fake Tool Execution via Spurious Memory Writes},
  institution = {Elren},
  year        = {2026},
  month       = {December},
  url         = {https://elren.app/research/phoneact-strict}
}
```
