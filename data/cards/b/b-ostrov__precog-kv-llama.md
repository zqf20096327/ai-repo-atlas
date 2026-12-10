# b-ostrov/precog-kv-llama

⭐ 3 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/b-ostrov/precog-kv-llama) · [官网](https://huggingface.co/B-ostrov/PreCogKV-v1.0-Decider4B-Qwen38) · 个人维护

**为 llama.cpp 提供 KV-cache 直接注入与结构化预填充加速的模块集**

基于 llama.cpp 的开源实现：由 4B Decider 模型生成潜空间表示，直接写入接收端量化模型的 KV cache 与稀疏索引器，跳过思维 token 决策与 2,000–12,000+ token 结构化工具输出的逐 token 预填充。包含 Steering Projector、Structured Mapper、Format Gate 三个模块，需对 llama-server 打补丁后源码编译。支持单机（Apple Silicon/Linux GPU）与 RDMA 多节点集群两种模式，对外暴露 OpenAI 兼容代理端口。不含基础模型权重，需用户自备 GGUF 权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个模块合计 1.72 GB，直接写入量化 KV cache，无文本指令开销
- 单机与 RPC/RDMA 多节点集群两种运行模式
- 提供 OpenAI 兼容 drop-in 代理端口（:8095）
- 附 BENCHMARKS.md / ARCHITECTURE.md / ROADMAP.md 文档

## 适用场景

- 降低 Agent 工作流中结构化 MCP/API 工具输出的预填充延迟
- 在混合推理大模型上减少思维 token 决策开销
- 在 Mac + NVIDIA 集群上分布式运行并加速推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **PreCogKV 1.0** is an open-source, production `llama.cpp` implementation inspired by direct latent KV-cache commun
> L61: ## Quickstart (`llama.cpp` — Single Machine OR Multi-Node Cluster)
> L65: PreCogKV adds a clean opt-in `/internal/swat` KV-insertion endpoint (`insert_rows`, `qwen4exp` sparse-attention `ma

## 星数曲线

```mermaid
xychart-beta
    title "b-ostrov/precog-kv-llama 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `1d0aa85a8192` · [字段定义](../../DATASET.md)*
