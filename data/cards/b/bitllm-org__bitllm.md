# bitllm-org/bitllm

⭐ 56 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bitllm-org/bitllm) · [官网](https://bitllm.org) · 组织维护 · 中文 README

**本地 LLM 的 P2P 共享网络：分享你的模型，使用他人的**

用 Go 编写的点对点网络节点，每个节点运行同一二进制文件。节点将用户已运行的 OpenAI 兼容模型服务器（如 vLLM、Ollama 等）通过 --upstream 接入网络，并提供监听 127.0.0.1:7778 的本地网关，按 OpenAI 与 Anthropic 协议应答来自其他节点的请求。节点通过 Kademlia DHT、gossip、mDNS 与 DNS 种子列表相互发现，NAT 场景经 relay 与 hole punching 直连；网络无协调器、无数据库，仅 DNS 与静态站点集中托管。安装脚本按平台下载校验过的二进制至本地目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制四角色：节点、serving node、public relay、seed
- 网关支持 OpenAI 与 Anthropic 协议，代理指向即可使用
- 模型以 Hugging Face repo id 命名，同名节点可互换应答
- 提供 --concurrency、--max-tokens、审计与信用额度等共享控制参数

## 适用场景

- 把我已有的本地模型服务器接入 P2P 网络供他人使用
- 通过本地网关让 agent 请求网络中任意节点提供的模型
- 运行 public relay 或 seed 为网络提供中继与引导能力

## 场景标签

 · 领域:LLM 基础设施/推理网络

## 证据(README 行号)

> L13: Every node runs the same binary. It can share an OpenAI-compatible server you already run
> L14: (vLLM, SGLang, llama.cpp, Ollama, LM Studio, MLX...), and it gives you a local gateway that
> L36: - **Your node** runs the same binary as everyone else. Its gateway listens on

## 星数曲线

```mermaid
xychart-beta
    title "bitllm-org/bitllm 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 24 --> 55
    line [26, 27, 28, 29, 30, 31, 39, 46, 53]
```

2026-11-19 26 → 2026-12-18 53（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `86a592b497c1` · [字段定义](../../DATASET.md)*
