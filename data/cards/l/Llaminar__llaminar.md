# Llaminar/llaminar

⭐ 55 · C++ · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 个人维护

**C++ 编写的 LLM 推理引擎：在 CPU/NVIDIA/AMD GPU 上运行 GGUF 模型**

Llaminar 是一个以 C++ 实现的 LLM 推理引擎，可在 x86-64 CPU、NVIDIA GPU、AMD GPU 或三者混合环境中运行 GGUF 模型，采用持久化协作式 per-layer megakernel 架构与自有 NativeQuantised 内核，支持设备常驻 GPU graph 捕获与自动多 GPU/集群放置。给定模型与上下文长度后由自动规划器决定硬件使用方式，支持张量并行、流水线并行与 MoE expert 放置；通过 Docker 镜像分发，启动一个 OpenAI 兼容的 HTTP 服务器。当前处于 alpha 阶段，官方声明预期存在未完善之处。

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
- 提供 OpenAI 兼容 HTTP 服务器，支持张量/流水线并行与 MoE expert 放置
- 支持 MTP 投机解码、多模态图像输入（--mmproj）
- 发布前在 4xMI50 与 2xRTX 3090 上进行 KLD 精度与基准认证

## 适用场景

- 在本地 CPU 或 GPU 上运行 GGUF 格式的大语言模型
- 混合 NVIDIA 与 AMD 显卡的多 GPU 推理部署
- 在 DGX Spark 等 ARM64 设备上运行本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L9: Give Llaminar a GGUF model and a context size, and its auto planner chooses how
> L88: The three steps below start an OpenAI-compatible HTTP server. Run the setup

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `38ce5165f216` · [字段定义](../../DATASET.md)*
