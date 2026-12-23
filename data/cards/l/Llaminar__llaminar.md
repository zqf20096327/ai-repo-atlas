# Llaminar/llaminar

⭐ 51 · C++ · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 组织维护

**C++ 编写的 LLM 推理引擎：在 CPU/GPU 混合硬件上运行 GGUF 模型**

用 C++ 编写的 LLM 推理引擎，可在 x86-64/ARM64 CPU、NVIDIA GPU（CUDA）与 AMD GPU（ROCm）或三者混合部署上运行 GGUF 模型。核心机制包括 per-layer megakernel 架构、NativeQuantised 量化内核、设备驻留 GPU graph、自动多 GPU/集群 placement、张量与流水线并行、MoE expert 放置与 MTP 投机解码。通过 Docker 镜像分发，启动 OpenAI 兼容 HTTP 服务；自动规划器按硬件选择执行方案并可保存复用。README 声明项目处于 alpha 阶段。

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

- 支持 CPU、NVIDIA CUDA、AMD ROCm 及混合部署（同一部署内可混用两家 GPU）
- 自动 planner 根据硬件生成并保存执行方案，支持 TP/PP/MoE expert 放置
- 启动 OpenAI 兼容 HTTP 服务器，支持图像输入（--mmproj）与 MTP 投机解码
- 提供经过认证测试的固定版本与 master 分支 Docker 镜像（AVX512/AVX2/ARM64）

## 适用场景

- 在本地 CPU 或 AMD/NVIDIA GPU 上运行 GGUF 格式的大模型并对外提供 API
- 在多卡或 CPU+GPU 混合环境下对大模型做并行切分部署
- 使用 DGX Spark（GB10）等设备进行本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L9: Give Llaminar a GGUF model and a context size, and its auto planner chooses how
> L87: The three steps below start an OpenAI-compatible HTTP server. Run the setup

## 星数曲线

```mermaid
xychart-beta
    title "Llaminar/llaminar 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-23"]
    y-axis "stars" 47 --> 52
    line [48, 49, 50, 51, 51]
```

2026-11-24 48 → 2026-12-23 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c0983e445508` · [字段定义](../../DATASET.md)*
