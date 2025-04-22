# Language Models are Unsupervised Multitask Learners (GPT-2)

**Paper**: Radford et al., 2019 — https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf

## The idea
Scale up GPT-1 to 1.5B parameters, train on a large diverse web corpus (WebText), and zero-shot becomes meaningful.

## Why it matters
Showed that scale + data diversity → emergent capabilities. Previously, each task needed fine-tuning. GPT-2 could do QA, translation, summarization zero-shot by just prompting.

## What I took away
- **Scaling is a research program**, not a lazy shortcut. The GPT-2 → 3 → 4 trajectory was a deliberate bet.
- The model is a unidirectional decoder-only transformer — same architecture as the decoder block in "Attention Is All You Need", just trained at scale.
- Zero-shot prompting is emergent at scale; it's essentially non-existent at GPT-1 size.
