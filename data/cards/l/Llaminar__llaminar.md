# Llaminar/llaminar

⭐ 55 · C++ · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 组织维护

**C++ 编写的 LLM 推理引擎：在 CPU/NVIDIA/AMD GPU 上运行 GGUF 模型**

用 C++ 编写的 LLM 推理引擎，可在 x86-64/ARM64 CPU、NVIDIA GPU、AMD GPU 或三者混合部署上运行 GGUF 模型。采用 per-layer megakernel 架构与自有量化内核，自动规划器根据给定模型与上下文长度选择硬件布局，支持张量并行、流水线并行、MoE expert 放置与 MTP 投机解码。以 Docker 镜像分发，启动 OpenAI 兼容 HTTP 服务器，当前处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 CPU、NVIDIA CUDA、AMD ROCm 及混合部署，自动选择设备布局
- 提供 OpenAI 兼容 HTTP 服务器，支持图像输入与 MTP 投机解码
- 张量/流水线并行、MoE expert 放置与多 GPU/集群 placement
- 发布经 PyTorch/HF KLD 准确度面板与基准测试认证

## 适用场景

- 在 AMD GPU 或 CPU/GPU 混合环境下本地部署 GGUF 模型
- 通过 OpenAI 兼容接口对外提供模型服务
- 按硬件自动生成并复用推理 placement 计划

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L88: The three steps below start an OpenAI-compatible HTTP server. Run the setup
> L9: Give Llaminar a GGUF model and a context size, and its auto planner chooses how

## 星数曲线

```mermaid
xychart-beta
    title "Llaminar/llaminar 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-12-04 50 → 2027-01-02 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bd20334c1e46` · [字段定义](../../DATASET.md)*
