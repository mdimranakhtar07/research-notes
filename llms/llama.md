# LLaMA: Open and Efficient Foundation Language Models

**Paper**: Touvron et al., Meta, 2023 — https://arxiv.org/abs/2302.13971

## The idea
Train smaller-than-GPT-3 models on much more data, following Chinchilla-ish recipes. Release the weights (sort of).

## Architectural choices worth remembering
- **Pre-norm** (RMSNorm, specifically) instead of post-norm
- **SwiGLU** activation in FFN
- **Rotary positional embeddings** (RoPE) instead of learned or sinusoidal
- **No bias** in linear layers

## Result
LLaMA-13B competitive with GPT-3 (175B) on many benchmarks. LLaMA-65B roughly parity with Chinchilla-70B.

## What I took away
- The LLaMA architectural recipe (RMSNorm + SwiGLU + RoPE) is essentially the default modern transformer. Every open model since uses close to this.
- Releasing weights, even under a restrictive license, kicked off the entire open-source LLM ecosystem.
