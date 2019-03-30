# Soft Actor Critic (SAC)

SAC (Haarnoja et al., 2018a) incorporates maximum entropy reinforcment learning, where the agent's goal is to maximize expected reward and entropy concurrently. Combined with TD3, SAC achieves state of the art performance in various continuous control tasks. SAC has been extended to allow automatically tuning of the temperature parameter (Haarnoja et al., 2018b), which determines the importance of entropy against the expected reward.

- [Example Script on LunarLander](/scripts/examples/lunarlander_continuous_v2/sac.py)
- [ArXiv Preprint](https://arxiv.org/abs/1801.01290) (Original SAC)
- [ArXiv Preprint](https://arxiv.org/abs/1812.05905) (SAC with autotuned temperature)