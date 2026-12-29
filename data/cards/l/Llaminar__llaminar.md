# Llaminar/llaminar

⭐ 52 · C++ · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 组织维护

**C++ 编写的 LLM 推理引擎，在 CPU/NVIDIA/AMD GPU 上运行 GGUF 模型**

用 C++ 实现的 LLM 推理引擎，支持 x86-64/ARM64 CPU、NVIDIA（CUDA）与 AMD（ROCm）GPU 及混合部署，通过 per-layer megakernel 架构、自有量化 kernel 与 GPU graph 运行 GGUF 模型。给定模型和上下文长度后自动规划硬件布局，支持张量并行、流水线并行、MoE 专家放置与 MTP 投机解码。以 Docker 镜像（GHCR）分发，启动 OpenAI 兼容 HTTP 服务。README 声明项目处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动规划 CPU/GPU/多卡及混合厂商部署，支持 TP/PP 与 ExpertOverlay
- 支持 CUDA（sm86/sm_121）与 ROCm（gfx906/gfx1100）及 CPU AVX512/AVX2/NEON 镜像
- 启动 OpenAI 兼容 HTTP 服务，支持图像输入（vision 检查点）
- MTP 动态投机解码与 Q8_1 Hadamard KV cache

## 适用场景

- 在自己的 CPU 或 NVIDIA/AMD GPU 上本地部署 GGUF 模型并提供 API 服务
- 混合 NVIDIA 与 AMD 显卡的服务器上做多卡推理
- 在无 GPU 的 Linux 服务器上用 CPU 跑模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L88: The three steps below start an OpenAI-compatible HTTP server. Run the setup
> L196:   --name llaminar "$LLAMINAR_IMAGE" serve \

## 星数曲线

```mermaid
xychart-beta
    title "Llaminar/llaminar 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-27", "2026-12-29"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-30 48 → 2026-12-29 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0a0a07cb2dfc` · [字段定义](../../DATASET.md)*
