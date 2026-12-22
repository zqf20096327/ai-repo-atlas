# bitllm-org/bitllm

⭐ 58 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bitllm-org/bitllm) · [官网](https://bitllm.org) · 组织维护 · 中文 README

**p2p 分享本地模型的 OpenAI/Anthropic 兼容网关节点**

单二进制 Go 程序：在本机运行后提供 `127.0.0.1:7778` 的 OpenAI 与 Anthropic 兼容端点，请求经 Kademlia DHT 与 gossip 找到网络中运行该模型的对等节点并转发。用户可将自有 vLLM/SGLang/llama.cpp/Ollama 等服务器接入共享，服务换取积分凭据，可通过 pool 以 USDC/ETH 结算。支持 TEE 密封模型、NAT 中继与打洞、点对点审计。Beta 阶段，MIT 许可，README 明确列出隐私与信任限制。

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

- 单二进制提供 OpenAI 与 Anthropic 兼容端点（/v1/chat/completions、/v1/messages）
- Kademlia DHT + gossip 对等发现，relay 与 hole punching 穿越 NAT
- 分享模型赚取签名凭据，可通过 pool 以 USDC/ETH 出售（仅开放权重模型）
- tee/ 模型在 TEE 上密封，中继机器无法读取提示词

## 适用场景

- 让 Claude Code/Cline 等 agent 直接使用网络中的开放模型
- 把闲置 GPU 上的模型服务器共享给网络并获取积分
- 无账号、无需端口转发的本地 LLM 接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: BitLLM connects people who run open models on their own machines. Run one binary and you get an
> L21: serves the model you ask for. Point it at your own vLLM, SGLang, llama.cpp, Ollama, LM Studio or MLX
> L78: The gateway speaks OpenAI (`/v1/chat/completions`, `/v1/completions`) and Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "bitllm-org/bitllm 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 24 --> 61
    line [27, 28, 29, 30, 31, 39, 46, 53, 56, 58, 58]
```

2026-11-23 27 → 2026-12-22 58（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b04aa846584c` · [字段定义](../../DATASET.md)*
