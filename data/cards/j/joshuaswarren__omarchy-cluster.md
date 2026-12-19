# joshuaswarren/omarchy-cluster

⭐ 30 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/joshuaswarren/omarchy-cluster) · 个人维护

**跨 Apple Silicon Mac 与 Omarchy Linux 分片运行一个本地模型，聚合为 OpenAI 兼容端点**

omarchy-cluster 将局域网内多台机器（macOS Mac、Omarchy M+ Linux Mac，甚至 iPhone）组成推理集群：discover 用 mDNS 发现节点，probe 测量节点间链路并固定最快线路，place 检查模型与各节点层数容量，serve 通过 token 认证的节点 agent 启动流水线 rank，在 :8020 暴露一个 OpenAI 兼容端点。每台机器只持有自己的层与 KV cache，不跨机共享内存。文档明确分片以速度换容量，单机能装下时应先单机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机流水线分片运行单个本地模型，统一 OpenAI 兼容端点（:8020）
- mDNS 发现、节点对链路测量与层容量规划，每节点独立内存
- 四种引擎：mlx（默认）、llama.cpp RPC、Sushi、joint
- 节点 agent TLS+token 认证，guard 按内存阈值自动停止

## 适用场景

- 单个模型在任何一台 Mac 上装不下时跨多机分片运行
- 用 Mac Studio 加 Omarchy Linux Mac 加 x86 CUDA 机器组本地推理集群
- 在局域网内提供本地 OpenAI 兼容 API 给应用调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: omarchy-cluster runs one local model across the machines on your network: Macs on
> L22: decide which node runs which layers, and serve the cluster as one
> L49: plans, launches one pipeline rank per node through its token-authed agent, and

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/omarchy-cluster 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 24 --> 31
    line [25, 27, 29, 30, 30]
```

2026-11-20 25 → 2026-12-19 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1cb5b7dd1dc5` · [字段定义](../../DATASET.md)*
