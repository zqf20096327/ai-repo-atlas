# moltis-org/moltis

⭐ 3,006 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 个人维护

**Rust 单二进制自托管个人 agent 服务器，多渠道消息接入**

以单个 Rust 二进制运行的本地优先持久 agent 服务器：内置沙箱执行（Docker/Podman、Apple Container、WASM）、多 LLM provider 接入、语音 I/O（8 TTS + 7 STT）、向量+全文记忆检索、MCP 工具（stdio + HTTP/SSE），并接入 Telegram、Signal、WhatsApp、Discord、Teams、Slack 等消息渠道。提供 Web UI、Android/iOS 客户端与桌面应用。源码约 270K 行、59 个模块化 crate，MIT 许可；从源码构建需 just 与 Node.js（Tailwind）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制运行，沙箱容器隔离命令执行，密钥不出本机
- 多渠道消息接入（Telegram/Signal/WhatsApp/Discord/Teams/Slack/Nostr）与语音 I/O
- SQLite + FTS + 向量混合记忆与跨会话召回
- MCP（stdio + HTTP/SSE）、技能系统与 15 个生命周期 hook

## 适用场景

- 在自有硬件上自托管一个跨 Telegram/Discord 等渠道可用的个人 agent
- 对数据不出本机、命令需沙箱隔离有要求的 agent 部署
- 接入 MCP 服务器扩展 agent 工具能力
- 在树莓派等受限设备上以 lightweight 特性运行 agent 服务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L113: - **AI Gateway** — Multi-provider LLM support (OpenAI Codex, GitHub Copilot, Local), streaming responses, agent lo
> L114: - **Communication** — Web UI with command-palette agent prompts and Markdown copy/export, Telegram, Signal, Micros
> L129: Moltis is a **local-first persistent agent server** — a single Rust binary that

## 星数曲线

```mermaid
xychart-beta
    title "moltis-org/moltis 星数(近 19 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 2957 --> 3007
    line [2961, 2968, 2970, 2972, 2976, 2978, 2981, 2982, 2985, 2988, 2989, 2991, 2994, 2996, 2997, 2998, 3000, 3002, 3003]
```

2026-11-15 2,961 → 2026-12-14 3,003（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0537f8e9a323` · [字段定义](../../DATASET.md)*
