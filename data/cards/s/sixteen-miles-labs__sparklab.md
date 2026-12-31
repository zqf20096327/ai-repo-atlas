# sixteen-miles-labs/sparklab

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sixteen-miles-labs/sparklab) · 组织维护

**在 NVIDIA DGX Spark 本地运行前沿开源权重模型的推理引擎**

SparkLab 面向 NVIDIA DGX Spark（GB10 芯片）的本地单机推理产品，由 SixteenMiles Labs 开发。关键机制包括：不可变模型 recipe（固定版本并校验来源）、统一内存准入规划（显式预算权重/专家缓存/KV 状态，不计 swap）、可恢复的 checkpoint 获取、FTW 专家库配合 NVMe 缓存使选定 MoE 模型超出物理内存运行、提供 OpenAI 与 Anthropic 兼容的本地回环 API。限制：仅支持单一硬件档位（GB10/128GB 统一内存/ARM64 Linux），不支持多节点与高并发服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- GB10-native 推理：sparklab doctor 校验架构、CUDA、统一内存、swap、NVMe 支持
- FTW 专家库 + NVMe 缓存使 MoE checkpoint 超出物理内存运行
- OpenAI Chat Completions/Responses 与 Anthropic Messages 兼容 API，支持流式、推理与工具调用
- 内置模型组合含 Qwen、DeepSeek、GLM、Kimi 等多个 MoE checkpoint，附量化与 tok/s 数据

## 适用场景

- 在 DGX Spark 上本地私有运行前沿开源权重模型
- 为本地 Agent 工作流提供 OpenAI/Anthropic 兼容 API 端点
- 在 128GB 统一内存上运行参数量超过物理内存的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L29: SparkLab is a GB10-native inference product for local, single-system deployments. It
> L62: - **Stable local APIs:** OpenAI Chat Completions, Responses, and Anthropic Messages share
> L24:  Run frontier open-weight models privately on NVIDIA DGX Spark.

## 星数曲线

```mermaid
xychart-beta
    title "sixteen-miles-labs/sparklab 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b47a0db32ebf` · [字段定义](../../DATASET.md)*
