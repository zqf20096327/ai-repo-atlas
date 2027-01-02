# Kwaai-AI-Lab/KwaaiNet

⭐ 28 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Kwaai-AI-Lab/KwaaiNet) · [官网](https://www.kwaai.org) · 组织维护

**给想贡献闲置算力的用户：加入去中心化 LLM 推理网络**

Kwaai 基金会维护的去中心化 AI 节点软件，本仓库提供 kwaainet 命令行工具与守护进程。节点通过 Petals 风格的 block sharding 在多台 CPU/CUDA/Apple Silicon 机器间分片共享大模型，也可通过 Ollama 提供整模型推理；提供 OpenAI 兼容的本地 chat-completion API、Ed25519 身份与可验证凭证构成的信任图、VPK 多租户向量存储及本地 RAG。安装覆盖 macOS/Linux/Windows/RISC-V；macOS 分片路径在 v0.6.8 前因 Metal 解码较慢默认转用整模型方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Petals 风格 block sharding 跨机器共享单个大模型（CPU/CUDA/MLX）
- OpenAI 兼容的本地 HTTP API 端点（/v1/chat/completions）
- Ed25519 身份 + W3C 可验证凭证 + 本地信任分数的去中心化信任图
- 多平台分发：shell/PowerShell 安装器、Homebrew、cargo binstall、Nix、源码构建

## 适用场景

- 把闲置的本地机器算力贡献给去中心化推理网络
- 在自己的设备上跑 OpenAI 兼容端点做 chat-completion 请求
- 在社区自有基础设施上运行智能体而非租用闭源平台

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **πOS™ runs the node. KwaaiNet is the network.** πOS™ is Kwaai's operating system for Personal AI. Install it on a d
> L11: - **Shared LLM compute** over heterogeneous CPUs/GPUs. Petals-style **block sharding** pools a single oversized mod
> L16: From an app's point of view, KwaaiNet looks like a familiar chat-completion style HTTP API. Under the hood, it is a

## 星数曲线

```mermaid
xychart-beta
    title "Kwaai-AI-Lab/KwaaiNet 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-04 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `19d6c8b536ad` · [字段定义](../../DATASET.md)*
