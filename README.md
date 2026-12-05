### RL AI · Ray Canivel

I build reinforcement-learning environments and evaluations from data that is already verified, starting with real
software history: each task is a commit or pull request, and the reward is whether that change's own tests pass.

**Main work:** [local-rlvr](https://github.com/rl-ai/local-rlvr): the environment, training and eval code, and a run
card for every experiment (hypothesis and gates committed before the run). Latest: GRPO on Qwen4-35B-A3B beat the base
model on held-out commits (+3.9 points, 95% CI +0.5 to +7.4). Next: multi-step maintenance tasks.

**Write-ups:** https://rlailabs.substack.com

**Also here:** [aerial](https://github.com/rl-ai/aerial) (operations for agent fleets),
[ticket-hub](https://github.com/rl-ai/ticket-hub), [anon-gw](https://github.com/rl-ai/anon-gw) (the tooling the
experiments run on).

Background: 14 years of data science and data engineering (Meta, Apple). Contact: ray@rlai.io
