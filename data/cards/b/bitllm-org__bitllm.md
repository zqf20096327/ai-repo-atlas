# bitllm-org/bitllm

⭐ 58 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bitllm-org/bitllm) · [官网](https://bitllm.org) · 组织维护 · 中文 README

**把本地开源模型经 P2P 网络共享的兼容端点节点**

单二进制（Go 编写，无 C 依赖）运行后在本机 127.0.0.1:7778 提供 OpenAI 与 Anthropic 兼容 API 网关，请求由 P2P 网络中提供该模型的节点应答。节点间通过 Kademlia DHT 与 gossip 发现，NAT 后经 relay 与 hole punching 连接；用户可将自有 vLLM/SGLang/llama.cpp/Ollama 等服务器的模型共享给网络，共享按签名收据记入积分，可通过池出售 token。提供 TEE 加密模型（tee/ 前缀）、节点审计选项，及 Claude Code、Cline 等现有客户端的直接接入。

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

- 本地 OpenAI (/v1/chat/completions) 与 Anthropic (/v1/messages) 兼容网关
- Kademlia DHT + gossip 的 P2P 发现，NAT 场景经 relay 与 hole punching 连接
- 共享自有模型服务器（vLLM/SGLang/llama.cpp/Ollama/LM Studio/MLX）赚积分
- tee/ 前缀模型在 TEE 中密封运行，中继节点无法读取提示词

## 适用场景

- 在 Claude Code 等现有 agent 客户端中直接使用网络上的开源模型
- 把自己 GPU 机器上的模型服务器共享给网络并获取积分
- 无需账号即可通过本地网关调用社区共享的开源模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: BitLLM connects people who run open models on their own machines. Run one binary and you get an
> L78: The gateway speaks OpenAI (`/v1/chat/completions`, `/v1/completions`) and Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "bitllm-org/bitllm 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 24 --> 61
    line [27, 28, 29, 30, 31, 39, 46, 53, 56, 58, 58]
```

2026-11-24 27 → 2026-12-23 58（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `600420a362b3` · [字段定义](../../DATASET.md)*
