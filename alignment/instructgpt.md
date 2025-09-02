# Training language models to follow instructions with human feedback (InstructGPT)

**Paper**: Ouyang et al., 2022 — https://arxiv.org/abs/2203.02155

## The idea
Take a pretrained LM and fine-tune it with human feedback to follow instructions better. Three stages:
1. **SFT** (supervised fine-tuning) on human demonstrations
2. **Reward model** trained on human comparisons between model outputs
3. **RLHF** — use PPO to fine-tune the LM to maximize the reward model's score

## What I took away
- Instruction-following is not a capability of pretrained LMs; it's learned in post-training. A base model pretrained only on web text doesn't follow instructions — it continues text.
- **Rank-based feedback** (comparisons) is more reliable than absolute ratings. Humans agree on "A is better than B" more than on "A is a 7/10".
- The 1.3B InstructGPT was preferred by labelers over the 175B base GPT-3. Alignment > scale for instruction-following.
