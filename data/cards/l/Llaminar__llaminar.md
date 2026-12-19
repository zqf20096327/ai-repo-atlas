# Llaminar/llaminar

⭐ 51 · C++ · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Llaminar/llaminar) · [官网](https://llaminar.ai) · 组织维护

**C++ 编写的 LLM 推理引擎：在 CPU/GPU 上运行 GGUF 模型**

以 C++ 实现的 LLM 推理引擎，可在 x86-64/ARM64 CPU、NVIDIA GPU、AMD GPU 或三者混合部署上运行 GGUF 模型。采用 per-layer megakernel 架构、自研量化 kernel、device-resident GPU 图与自动多 GPU/集群放置；给定模型与上下文长度后由 auto planner 生成执行计划，可保存复用。支持张量并行、流水线并行与 MoE 专家放置，以及 MTP 投机解码。通过 Docker 镜像分发，启动 OpenAI 兼容 HTTP 服务。README 声明项目处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 CPU、NVIDIA CUDA、AMD ROCm 及混合部署
- auto planner 自动生成并保存硬件执行计划
- 张量/流水线并行与 MoE 专家放置
- OpenAI 兼容 HTTP 服务，Docker 镜像分发

## 适用场景

- 在本地 CPU 或混合 NVIDIA/AMD GPU 环境部署 GGUF 模型
- 多 GPU/集群环境下做张量并行推理服务
- 对特定量化档位（UD-IQ1_M 至 Q8_0）运行认证过的基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Llaminar runs large language models on CPUs, NVIDIA GPUs, AMD GPUs, or a mix of
> L85: The three steps below start an OpenAI-compatible HTTP server. Run the setup
> L198: Llaminar checks the model and available memory, then chooses a device layout

## 星数曲线

```mermaid
xychart-beta
    title "Llaminar/llaminar 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 47 --> 52
    line [48, 49, 50, 51, 51]
```

2026-11-20 48 → 2026-12-19 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3df2a9bfb531` · [字段定义](../../DATASET.md)*
