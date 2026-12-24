# GoBrrr-ai/mjolnir

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/GoBrrr-ai/mjolnir) · [官网](https://gobrrr-ai.github.io/mjolnir/) · 组织维护

**面向边缘 GPU 的 LLM 推理服务优化镜像、内核与 CLI**

Mjolnir 由四部分组成：针对 Jetson AGX Thor（CuTe DSL/tcgen05）与 Jetson Orin（mma.sync）分别编写的 decode-attention 内核、面向 vLLM 的 6-bit e2m3 KV cache（较 fp8 减少约 25% 字节）、承载这些补丁的 vLLM 镜像，以及一个可从 YAML 配置启动服务、运行基准测试并生成文档的 CLI。支持平台为 Jetson AGX Thor、Jetson Orin 与 DGX Spark，需要 Docker 与 NVIDIA Container Toolkit 及 uv；服务 API 默认无鉴权，需自行控制暴露面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按芯片平台分别编写的 decode-attention 内核（Thor tcgen05 / Orin mma.sync）
- 6-bit e2m3 KV cache 集成进 vLLM，同显存容纳更多 token
- CLI 覆盖 serve/bench/verify/calibrate/plot，输出可复现的 JSON 基准数据
- 模型即 YAML 配置文件，支持配置目录扩展与 A/B 基准对比

## 适用场景

- 在 Jetson 或 DGX Spark 上以自托管 vLLM 服务运行 Qwen 系列模型
- 对同一模型的多种量化/内核配置做可复现的吞吐与延迟基准对比
- 在边缘设备有限的显存内承载更长上下文的推理服务

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13:  Mjölnir — faster, bigger-context LLM serving on edge GPUs : a dedicated decode kernel per platform, a tuned vLLM i
> L27: **Mjolnir makes LLM serving on edge GPUs faster and roomier.** It is four things:
> L32: - a **CLI** that serves models from YAML configs and benchmarks every claim.

## 星数曲线

```mermaid
xychart-beta
    title "GoBrrr-ai/mjolnir 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 37
    line [14, 16, 17, 18, 19, 20, 21, 23, 26, 27, 29, 30, 32, 33, 34, 35, 35]
```

2026-11-25 14 → 2026-12-24 35（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3d45f5ef9db9` · [字段定义](../../DATASET.md)*
