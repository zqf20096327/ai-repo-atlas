# enapt/SwarmLLM

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**本地运行开源 LLM 的应用，多机互联网协同跑大模型**

Rust 编写的开源应用（MIT/Apache-2.0），在 Windows/Mac/Linux 本地运行 GGUF 开源模型，提供 ChatGPT 风格聊天界面与兼容 OpenAI/Anthropic API 的本地服务（端口 8800），支持 chat completions、Responses API、embeddings、tool calls 与 MCP server。核心机制是将模型按层切分，通过 libp2p（QUIC/TCP、hole punching、Kademlia）让互联网上的多台计算机以 pipeline-parallel 方式协同运行单机装不下的模型（最大 70B）。单二进制分发，自动更新，Docker 与 .deb/.rpm 包另有提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI- 与 Anthropic- 兼容 API，支持 Claude Code、Open WebUI 等接入
- 基于 libp2p 的跨互联网 pipeline-parallel 分布式推理，支持最高 70B 模型
- 基于 Candle 的自有推理引擎，含自研 CUDA kernel 与 x86/Apple 芯片手写代码
- 模型分片传输并按 hash 校验，无中心服务器

## 适用场景

- 在个人电脑上离线使用私密 AI 助手，对话不出本机
- 将 Claude Code/Continue/Cline 等编码工具指向本地开源模型使用
- 多台家庭或办公电脑组网协同运行单机装不下的大模型
- 为智能家居（Home Assistant）或自建 agent 应用提供本地 API 后端

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L177: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L216: - **One binary, no runtime.** No Python, no services to install: the app,

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 89 --> 107
    line [90, 91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 106]
```

2026-11-20 90 → 2026-12-19 106（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `edeedb198bbb` · [字段定义](../../DATASET.md)*
