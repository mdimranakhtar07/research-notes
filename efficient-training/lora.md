# LoRA: Low-Rank Adaptation of Large Language Models

**Paper**: Hu et al., Microsoft, 2021 — https://arxiv.org/abs/2106.09685

## The problem
Full fine-tuning of a 7B+ model requires storing all optimizer states, gradients, and activations. That's 4-5x the model size in memory. Prohibitive on single consumer GPUs.

## The idea
Freeze the base weights `W`. For each weight matrix, learn a low-rank update `ΔW = B @ A` where `A` is `(r × d)` and `B` is `(d × r)`, with `r << d`. Typical `r` values: 4-64.

## Why it works
Empirically, the "update" needed to adapt a pretrained model to a new task has low intrinsic rank. You're not retraining the model, just nudging it.

## What I took away
- A LoRA adapter for a 7B model is ~10-50 MB, vs. 14 GB for the full weights. You can store hundreds of adapters on one disk.
- At inference, you can fold `ΔW` into `W`. No overhead vs. the base model.
- QLoRA combines LoRA with 4-bit quantization of the base model → 7B models fine-tunable on a 16 GB consumer GPU. Game changer for practitioners.
