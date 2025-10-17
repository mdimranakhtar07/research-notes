# Direct Preference Optimization (DPO)

**Paper**: Rafailov et al., 2023 — https://arxiv.org/abs/2305.18290

## The problem
RLHF (PPO) is complicated: train a reward model, then use RL with a KL penalty back to the reference policy. Lots of moving parts, unstable, needs careful hparam tuning.

## The idea
Skip the reward model. Directly optimize the policy from preference pairs using a closed-form objective derived from the same Bradley-Terry reward model assumption.

## Why it matters
- Same or better results than RLHF on most benchmarks.
- Much simpler training loop — no reward model, no PPO, no rollout.
- Became the default alignment method in the open-source community post-2023.

## What I took away
- DPO's objective has a clean intuition: move the log-ratio between "chosen" and "rejected" responses toward 1, penalized by KL to the reference.
- Most open-source instruction-tuned models (Zephyr, Tulu, etc.) use DPO now, not PPO.
