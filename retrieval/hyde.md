# HyDE: Hypothetical Document Embeddings

**Paper**: Gao et al., 2023 — https://arxiv.org/abs/2212.10496

## The idea
Instead of embedding the query directly, ask an LLM to generate a hypothetical answer to the query, then embed *that*. Retrieve against the corpus using the hypothetical-answer embedding.

## Why it works
Query vocabulary and answer vocabulary often differ. "Why do startups die" may not embed close to "most common cause of startup failure is running out of cash." HyDE reduces this mismatch by moving the query into answer-space.

## What I took away
- Helps on paraphrased queries, doesn't help on lookup queries.
- Adds LLM-generation latency per query. Not viable for real-time search without a cheap model.
- Very practical: cheap to add to an existing RAG stack; can be toggled per-query based on query type.
