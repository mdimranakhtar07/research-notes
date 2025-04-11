# Attention Is All You Need

**Paper**: Vaswani et al., NeurIPS 2017 — https://arxiv.org/abs/1706.03762

## The problem
Seq2seq was dominated by RNNs / LSTMs. These are inherently sequential — you can't parallelize across the time dimension. Training is slow, long-range dependencies are hard.

## The idea
Drop recurrence entirely. Use self-attention to let every token attend to every other token in parallel. Add positional encodings since the model no longer has a notion of order.

## Why it works
- **Parallelism**: all positions computed at once → massive throughput gain on GPUs.
- **Path length**: any token reaches any other in one step, not O(n) as in RNNs. Gradients don't have to flow through 100 time steps.
- **Attention as soft dictionary lookup**: query matches against keys, retrieves weighted values. Very general primitive.

## Results
BLEU state of the art on WMT'14 En-De and En-Fr, with a fraction of the training time.

## What I took away
- Attention is cheap to compute per layer but expensive per token pair (O(n²)). This is the core bottleneck every efficiency paper since has tried to break.
- Positional encoding is the hack that makes this work on sequences. Without it, attention is permutation-invariant.
