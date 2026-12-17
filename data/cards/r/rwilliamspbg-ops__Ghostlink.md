# rwilliamspbg-ops/Ghostlink

⭐ 89 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rwilliamspbg-ops/Ghostlink) · [官网](https://rwilliamspbg-ops.github.io/Ghostlink/) · 个人维护

**局域网异构集群上的分布式 LLM 推理编排工具**

用 Rust/Go 构建的自托管推理编排层：通过 llama.cpp 的 ggml-rpc 后端把 GGUF 模型权重切分到局域网内多台 CPU/GPU/NPU 机器上协同推理，自动发现节点并做硬件感知放置，对外暴露 OpenAI 兼容的 /v1/chat/completions API，并附带 React GUI、Go 网关与 CLI。提供预编译二进制、源码构建与 Docker 三种安装路径。面向拥有多台消费级硬件、希望自建推理集群的用户。SPSC 环形缓冲与 AF_XDP 属实验性研究组件，不承载正式推理路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置发现局域网节点，经 ggml-rpc 切分 GGUF 权重做跨机分布式推理
- OpenAI 兼容 /v1/chat/completions API 服务
- 自动探测 CUDA/DirectML/ROCm/Vulkan/Metal/NPU/CPU 加速器
- 三种安装方式：预编译二进制、源码构建、Docker compose

## 适用场景

- 把家里多台带 GPU/NPU 的电脑组成一个推理集群
- 在局域网内自托管 OpenAI 兼容的聊天 API 服务
- 跨混合 CPU/GPU/NPU 环境部署大模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: Discover LAN peers → Split GGUF model weights via `ggml-rpc` → Serve OpenAI-compatible `/v1/chat/completions`.
> L38: - OpenAI-compatible `/v1/chat/completions` API server.
> L55: - zero-config cluster formation across mixed CPU/GPU/NPU hardware already

## 星数曲线

```mermaid
xychart-beta
    title "rwilliamspbg-ops/Ghostlink 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-30", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 84 --> 90
    line [85, 86, 88, 89, 89]
```

2026-11-18 85 → 2026-12-17 89（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f8911bb7cc34` · [字段定义](../../DATASET.md)*
