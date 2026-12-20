# Hi, I'm Harsh Mulodhia

M.Tech Robotics student at **IIT Delhi** (department rank 3), B.Tech Mechanical Engineering from IIT Kanpur.
I work on **robot learning**: vision-language-action policies, reinforcement learning and control. I care about measuring results honestly, with paired tests, pre-registered gates and confidence intervals, and I report the nulls too.

- Thesis: generator-matching action heads for VLA-JEPA (simulation, LIBERO / LIBERO-Plus)
- Previously: Novus Hi-Tech, Mobile Robots division (May to Dec 2026), imitation policies on a bimanual OpenArm
- **Open to full-time roles from July 2027** in robot learning, controls, ML research and quantitative research

[LinkedIn](https://www.linkedin.com/in/harsh-mulodhia) · [Email](mailto:mulodhiaharsh@gmail.com)

---

## Selected work

### Thesis: generator-matching action heads for VLA-JEPA (Jul 2026 to present)
Keeps the VLA-JEPA backbone fixed and replaces its flow-matching action head one component at a time, each behind a pre-registered gate.
- Reproduced VLA-JEPA on LIBERO at **97.67%** (3 seeds; the paper reports 97.2%), with training on 8 x A100.
- **Camera-shift teacher-student distillation: +22.95 points on LIBERO-Plus Camera** (95% CI +19.7 to +26.2, 5 head seeds). The gain grows with shift difficulty. The pre-registered guard on nominal scenes failed narrowly (-0.35 against an allowed -0.3), and I report it that way.
- Six generator variants (diffusion, jump processes, a gripper CTMC, MCMC and others) in paired tests: none beat the baseline.
- GRPO on the flow head: +12.3 on training starts but +0.1 on unseen ones, so I report it as overfitting.
- Diagnosed terminal stalls (90.9% were blocked pushes) and built a recovery head: +11 to +14 points on the hardest task.

### Novus Hi-Tech: real-robot VLA work on OpenArm (May to Dec 2026)
- With one teammate: recorded bimanual demonstrations (pick-and-place, object transfer, cable insertion), trained **ACT and GR00T**, and ran them on the real robot through an async policy server; ported recording and deployment to an edge device.
- In a team of four: an **Isaac Lab** real-to-sim and Isaac Lab Mimic synthetic-data pipeline; policies trained on real and real + synthetic data were run on the real robot.
- Built a **ROS 2** runtime with latency-aware action chunking and a safety layer that reached 60 Hz in shadow mode, and found that the vendor stack never passed the language prompt to the policy.

### AMP Challenge, NeurIPS 2026 Competition Track: 8th of 40
With co-author Drona Manan Bajaj. A discrete generative sequence model paired with a fine-tuned property predictor on protein language-model embeddings.
Write-up: [doi:10.34740/KAGGLE/W/115949](https://doi.org/10.34740/KAGGLE/W/115949) · Code: [amp-ctmc-2027](https://github.com/HarshMulodhia/amp-ctmc-2027)

### TD-JEPA: critique and extension (COL8385, Special Topics in ML)
Reproduced TD-JEPA on OGBench and DMC Walker, found an interaction between two hyperparameters (+0.50, 95% CI 0.37 to 0.62), and found a sign error in the paper's actor-loss pseudocode.

### More
- **Quadrotor MRAC**: differential-flatness feedforward with model-reference adaptive control (projection, dead-zone, sigma-modification); hover error 3 to 12 mm RMS.
- **[ISR drone swarm](https://github.com/Cornerstone-swarm-drones/isr-rl-dmpc)**: distributed MPC with cost weights tuned by multi-agent PPO, ADMM consensus, EKF and ROS 2 (systems design).
- **QDGE**: LLM-driven code search (bandit + Go-Explore over Qwen3-Coder with vLLM) that also found four evaluator loopholes.
- **[Sudoku RL solver](https://github.com/HarshMulodhia/sudoku-solver)**: backtracking solver alongside PPO and Double DQN agents.
- **[GCS motion planning](https://github.com/HarshMulodhia/gcs_motion_planning)**: trajectory planning with Graphs of Convex Sets.

Most thesis and industry code is private. I'm happy to walk through it in an interview.

---

## Tools

**Learning:** PyTorch, Hugging Face, LeRobot, flow matching, diffusion, PPO / GRPO, imitation learning, offline RL, distillation
**Robotics and control:** ROS 2, Isaac Lab / Isaac Sim, MuJoCo, LIBERO, MPC, MRAC, Kalman filtering
**Deployment and infrastructure:** ONNX, TensorRT, NVIDIA Jetson, vLLM, Docker, Linux, HPC (A100, PBS)
**Languages:** Python, C++, SQL
