# Training Compute-Optimal Large Language Models (Chinchilla)

**Paper**: Hoffmann et al., DeepMind, 2022 — https://arxiv.org/abs/2203.15556

## The problem
Before Chinchilla, LLM scaling treated parameters and data independently. GPT-3 (175B params) was trained on ~300B tokens. Gopher (280B) similar ratio. Everyone assumed: bigger model = better, keep data roughly fixed.

## The idea
For a fixed compute budget, there's an optimal ratio of parameters to training tokens. Their empirical result: roughly **20 tokens per parameter** is compute-optimal, not the ~2 tokens/param everyone had been using.

## Result
Chinchilla (70B params, 1.4T tokens) outperforms Gopher (280B params, 300B tokens) on most benchmarks — 4x smaller model, same compute budget.

## What I took away
- Almost everyone in the 2020-2022 era was undertrained. The scaling laws they followed (Kaplan et al. 2020) had a flaw in how LR schedule interacts with data size.
- This paper changed what "big" means. Post-Chinchilla, Llama-series trains at ~1000+ tokens/param on smaller models for efficiency at inference.
- Inference cost is proportional to parameters, not training tokens. A smaller, overtrained model is strictly cheaper to serve.
