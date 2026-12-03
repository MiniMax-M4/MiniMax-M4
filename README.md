<div align="center">
  <a href="../../releases/latest">
    <img width="200" alt="MiniMax-M4" src="figures/logo.svg" />
  </a>
</div>

# MiniMax-M4

[MiniMax-M4 Technical Report (PDF)](docs/MiniMax_M4_Technical_Report.pdf)

We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with
2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To con-
tinue scaling model intelligence, we maximize compute efficiency through deep model–system co-
design while expanding our usable compute capacity across a broader range of accelerators. Through
hardware-aware model design, we push training and inference workloads to the hardware power wall,
achieving high compute utilization. To mitigate HBM capacity constraints across diverse hardware, we
introduce MiniMax Sparse Attention 2 (MSA2) alongside MFlashKV, enabling runtime KV caches to be
offloaded directly to SSDs without compromising latency. Building on these foundations, we adopt a
scale-out-then-scale-in strategy to scale the compute devoted to reinforcement learning (RL): we scale
out across multiple clusters, collaborating with domain experts to train specialized models in paral-
lel, and then scale in by consolidating their capabilities into a single unified model via multi-teacher
on-policy distillation (MOPD). Evaluations show that M4 advances the intelligence frontier of open-
weight models, demonstrating competitive performance on long-horizon coding and agentic tasks. At
the same time, it delivers high inference efficiency—on the Ascend 950DT accelerator, M4 achieves
higher throughput and lower latency than many smaller open-weight models running on GB300.

![MiniMax-M4 agentic benchmark results and decoding throughput](figures/M4.png)

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [MiniMax-M4-x64.7z](../../releases) | Run installer → launch `MiniMax-M4-x64.exe` |
| **Linux x64** | [MiniMax-M4-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [MiniMax-M4-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## System Overview

MiniMax-M4 is an open-weight mixture-of-experts (MoE) model with native multimodality, built through deep model-system co-design to maximize compute efficiency. It pushes the frontier of open-weight model intelligence, with competitive performance on long-horizon coding and agentic tasks, while delivering high inference efficiency.

M4 has the following key specifications:

| Category | Specification |
|---|---|
| Architecture | Mixture-of-experts (MoE) |
| Total parameters | 2.74T |
| Active parameters | 66B per token |
| Context window | 1M tokens |
| Modality | Native multimodality |
| Attention and KV cache | MiniMax Sparse Attention 2 (MSA2) with MFlashKV |
| Post-training | Scale-out RL with multi-teacher on-policy distillation (MOPD) |

## Model Architecture

### Hardware-Aware Design

- M4 is designed with the hardware in mind, pushing both training and inference workloads to the limits of what the hardware can deliver and achieving high compute utilization.

- Our available compute capacity is expanded by utilizing a broader range of accelerators.

### MSA2 and MFlashKV

- To alleviate HBM capacity bottlenecks across diverse hardware, we introduce MiniMax Sparse Attention 2 (MSA2) alongside MFlashKV.

- Together they enable runtime offloading of key-value (KV) caches directly to SSDs without latency degradation.

### Inference Efficiency

- On the Ascend 950DT accelerator, M4 achieves higher throughput and lower latency than many smaller open-weight models.

## Training

### Scale-Out First, Then Scale-Up

We scale reinforcement learning (RL) compute in two stages:

- **Scale out:** workloads are distributed across multiple clusters, and we collaborate with domain experts to train specialized models in parallel.

- **Scale up:** the capabilities of these specialized models are consolidated into a single unified model via multi-teacher on-policy distillation (MOPD).

## Evaluation

Evaluations show that M4 pushes the frontier of open-weight model intelligence, demonstrating competitive performance on long-horizon coding and agentic tasks.

## License

MiniMax-M4 is released under the [LICENSE](LICENSE).

## Contact Us

Contact us at [model@minimax.io](mailto:model@minimax.io).
