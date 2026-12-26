## Hi, I'm Sanghamitra 👋

I'm an **AI Inference Engineer at Armada** (Bellevue, WA), building real-time computer-vision and multimodal inference systems on NVIDIA GPUs. I work on where performance is actually lost — memory bandwidth, CPU–GPU synchronization, batching — from cloud A100s down to Jetson boards on drones.

- ⚡ Scaled production vision pipelines from **10 to 100+ concurrent video streams** on A100s at 2× throughput
- 🎯 Moved object tracking entirely onto the GPU, cutting host CPU load **25×**
- 🤖 Lately: making **AI agents** faster, cheaper and more reliable
- 🎓 M.S. Electrical & Computer Engineering, University of Washington, Seattle

### 🔧 Featured work

| Project | What it does |
|---|---|
| [**AgentCoz**](https://github.com/sanghamitrajohri/agentcoz) | Autotuner for agent tool calls: profiles the critical path, picks direct / programmatic / async execution per tool, predicts the gain and verifies it live. On an agent it had never seen: **1.29× faster in 5/5 runs**, answers still correct. |
| [**RecoverIQ**](https://github.com/sanghamitrajohri/recoveriq) | Cost-aware recovery for AI coding agents: picks the cheapest fix that works instead of retrying blindly. **42.9 clean fixes per dollar** vs 25.3 for hand-written rules, over 108 live runs. Demoed at AI Tinkerers × Women in AI, Seattle. |
| [**KV-caching for nanoGPT**](https://github.com/sanghamitrajohri/Systems_ML) | KV-cache implementation for **2× faster per-token generation**, plus Nsight profiling of the Llama decode layer across batch sizes and sequence lengths. |
| [**GDN kernels**](https://github.com/sanghamitrajohri/track-c-gdn) | Gated DeltaNet decode and prefill GPU kernels for the FlashInfer AI Kernel Generation Contest, MLSys 2026. |

### 📄 Research

- **Beyond Visual Line-of-Sight UAV for Search and Locate Operations** — AIAA SciTech 2024. Relay-drone system that extends search radius 1.5× for wilderness search and rescue.
- **Gait assessment with deep neural networks** — IEEE conference paper (2024) and a book chapter (2022) on classifying sensory gait signals.

All publications: [Google Scholar](https://scholar.google.com/citations?user=mle4mlAAAAAJ&hl=en)

### 🛠️ Toolbox

**Inference & GPU:** CUDA, OpenCL, Nsight Systems, NVIDIA A100 & Jetson · **ML:** PyTorch, TensorFlow, OpenCV, Claude API · **Languages:** Python, C/C++, SQL · **Infra:** Docker, Kubernetes, MLflow, AWS, GCP

### 📫 Connect

[Website](https://sanghamitrajohri.github.io/) · [LinkedIn](https://www.linkedin.com/in/sanghamitra-johri/) · [Google Scholar](https://scholar.google.com/citations?user=mle4mlAAAAAJ&hl=en)

Always happy to talk with people working on AI systems, inference and agents.
