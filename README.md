# Long-term memory for AI agents on a low-cost model — LongMemEval results

A memory layer that sits in front of any OpenAI-compatible model. Given a long chat history (~115K tokens) and a new question, it selects what the model needs to answer. **Storing memory costs zero LLM tokens.**

> The engine's code is not published. This repository contains the results and the evaluation protocol.

## Headline result

| LongMemEval_S · DeepSeek V4 Flash | Questions | Accuracy |
|---|---|---|
| **All questions** | **496** | **90.9 %** (±2.5, 95 % CI) |
| Held-out half (odd-numbered, never used for tuning) | 250 | 89.2 % (±3.8) |
| Development half (even-numbered) | 246 | 92.7 % |

| Cost per question | Input tokens per question | Median API latency | LLM tokens to store memory |
|---|---|---|---|
| ~0.0056 $ | ~17.7K (vs ~115K for the full history) | 2.7 s | **0** |

![Results](results.png)

## Accuracy by question type

| Type | Held-out (250) | Development (246) |
|---|---|---|
| Single-session (user) | 94.3 % | 97.1 % |
| Single-session (assistant) | 100 % | 95.8 % |
| Knowledge update | 94.9 % | 100 % |
| Temporal reasoning | 89.6 % | 92.4 % |
| Multi-session | 80.3 % | 85.1 % |
| Preferences | 80.0 % | 93.3 % |

## Cost

- **~85 % fewer input tokens per question** than sending the full history.
- **Zero LLM tokens to write memory.** Measured under the same model, Mastra Observational Memory spends ~137K tokens and Mem0 (open source) ~2.3M tokens to store one ~115K-token history.
- With DeepSeek V4 Flash (0.30 / 1.20 $ per M tokens): ~0.0056 $ per question, ~1.4 $ for 250 questions.

## Protocol

- Benchmark: LongMemEval_S cleaned (Wu et al., ICLR 2025): 500 questions over chat histories of ~115K tokens, six question types.
- Split: even-numbered questions were used during development; odd-numbered questions were kept aside and measured once.
- Model: DeepSeek V4 Flash via the official API, reasoning disabled, one answer per question, no retries, no ensembles.
- Judge: same model with the official LongMemEval judge templates.
- Development run stopped at 246 of 250 questions; the overall figure uses the 496 answered questions.

## Limits

- One benchmark and one answering model.
- Figures published by other vendors use different models, judges and scoring rules and are not directly comparable to these.

## Licensing

Available under licence, price on request, with independent verification of the results before purchase. For enquiries, open an issue in this repository.

All rights reserved.
