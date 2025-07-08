# Retrieval-Augmented Generation (RAG)

**Paper**: Lewis et al., 2020 — https://arxiv.org/abs/2005.11401

## The problem
LMs confabulate facts. They're great at reasoning and style but unreliable as a knowledge store.

## The idea
At inference, retrieve relevant documents from an external store (via embeddings) and condition the LM's generation on them. Train end-to-end so the retriever and generator are jointly optimized.

## What I took away
- The modern RAG stack rarely does joint end-to-end training — retrievers (off-the-shelf embeddings) and generators (frozen chat LMs) are trained separately. The original paper's joint training is overkill for most applications.
- The real engineering challenges in RAG are: chunking strategy, retrieval quality, reranking, and grounding (making the LM actually cite the retrieved docs rather than hallucinate).
- RAG is strictly better than pretraining for factuality + freshness, but worse for style + reasoning coherence that spans multiple retrieved chunks.
