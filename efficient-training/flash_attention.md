# FlashAttention

**Paper**: Dao et al., 2022 — https://arxiv.org/abs/2205.14135

## The problem
Standard attention is `O(n²)` FLOPs and `O(n²)` memory. The memory is the real killer — you materialize the full `n × n` attention matrix in HBM (GPU main memory) just to softmax it and throw it away.

## The idea
Do attention tile-by-tile in on-chip SRAM. Compute softmax incrementally using the "online softmax" trick (from Milakov & Gimelshein, 2018). Never materialize the full matrix.

## Result
2-4x faster attention on long sequences. Enables much longer context (8k+) without running out of memory.

## What I took away
- Memory bandwidth, not FLOPs, is often the bottleneck on modern GPUs. Papers that only count FLOPs are misleading.
- The "online softmax" trick is just a running-max normalization — clever and boring, but it unlocks everything.
- FlashAttention is now baked into most deep learning frameworks. It's the default, not the exception.
