# BERT

**Paper**: Devlin et al., 2018 — https://arxiv.org/abs/1810.04805

## The problem
Prior pretraining approaches (ELMo, GPT) were either shallow or unidirectional. You couldn't condition on both left and right context for understanding tasks.

## The idea
Masked language modeling. Randomly mask 15% of tokens and ask the model to predict them from bidirectional context. Plus next-sentence prediction (later found to be mostly useless).

## Why it works
Bidirectional context is strictly more information than unidirectional. For understanding tasks (classification, QA), this is a big deal.

## What I took away
- NSP doesn't really help — RoBERTa showed dropping it and training longer is better.
- The 80/10/10 rule for masking (80% [MASK], 10% random, 10% unchanged) is to reduce the train/test distribution shift. Without it, inference with no [MASK] tokens would behave differently from training.
- BERT is an encoder-only architecture. For generation you need a decoder (GPT) or encoder-decoder (T5).
