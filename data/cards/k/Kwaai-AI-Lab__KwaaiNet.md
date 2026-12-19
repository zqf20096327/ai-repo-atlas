# Kwaai-AI-Lab/KwaaiNet

⭐ 28 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Kwaai-AI-Lab/KwaaiNet) · [官网](https://www.kwaai.org) · 组织维护

**让个人设备成为去中心化 AI 网络节点的基础设施**

Kwaai Foundation 开发的去中心化节点软件（kwaainet CLI 与守护进程）：设备安装后成为 KwaaiNet 网络节点，通过 Petals 式分块切片在多台异构 CPU/CUDA/Apple Silicon 机器间共同承载大模型，或经 Ollama 提供整模型推理；对应用暴露 OpenAI 兼容的 chat-completion HTTP API。节点附带 Ed25519 身份与可验证凭证构成的信任图、VPK 多租户知识存储与本地优先 RAG。提供 shell/PowerShell 安装器、brew、cargo、Nix 等安装途径，支持 macOS/Linux/Windows 与 RISC-V 交叉编译。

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

- Petals 式分块切片在 CPU、CUDA 与 Apple Silicon (MLX) 上池化单个超大模型
- 通过 Ollama 在所有平台贡献整模型推理，注册 /kwaai/ollama-proxy 协议
- OpenAI 兼容的 /v1/chat/completions 本地端点
- Ed25519 身份、W3C 可验证凭证与本地信任评分的去中心化信任图

## 适用场景

- 把闲置的个人设备接入网络贡献 LLM 算力
- 自托管社区拥有的智能体基础设施而不租用闭源平台
- 对本地文档做本地优先的 RAG 与知识图谱检索

## 场景标签

`推理引擎` `RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L4: KwaaiNet is a decentralized AI node architecture for **Layer 8** — the trust and intelligence layer above the tradit
> L11: - **Shared LLM compute** over heterogeneous CPUs/GPUs. Petals-style **block sharding** pools a single oversized mod
> L16: From an app's point of view, KwaaiNet looks like a familiar chat-completion style HTTP API. Under the hood, it is a

## 星数曲线

```mermaid
xychart-beta
    title "Kwaai-AI-Lab/KwaaiNet 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `441391612ddd` · [字段定义](../../DATASET.md)*
