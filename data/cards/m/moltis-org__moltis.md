# moltis-org/moltis

⭐ 3,012 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 个人维护

**自托管的持久化个人 agent 服务器，单二进制运行**

以单个 Rust 二进制交付的本地持久化 agent 服务器：沙箱容器内执行命令、密钥不出本机，接入多 LLM 提供商并保留持久会话状态。内置语音 I/O（8 TTS + 7 STT）、长期记忆与跨会话召回、定时任务、Telegram/Signal/Discord/Teams/Slack 等多渠道，以及 MCP 工具与技能系统。面向想在自有硬件（Mac Mini、树莓派等）上运行个人助手的用户；源码构建需 just 与 Node.js（构建 Web UI 样式），亦提供安装脚本与 Docker 运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、沙箱化执行（Docker/Apple Container/WASM），密钥不出本机
- 多渠道接入：Telegram、Signal、Discord、Teams、Slack、Nostr、Web UI
- 多 LLM 提供商、长期记忆（向量+全文检索）与跨会话召回
- MCP（stdio + HTTP/SSE）、技能系统与 15 类生命周期 hook

## 适用场景

- 在自有硬件上运行无需云中转的个人 AI 助手
- 通过 Telegram/Discord/Teams 等消息渠道随时访问同一个助手
- 需要沙箱隔离执行命令与密钥加密保管的场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: # Moltis — A secure persistent personal agent server in Rust
> L113: - **AI Gateway** — Multi-provider LLM support (OpenAI Codex, GitHub Copilot, Local), streaming responses, agent lo
> L130: Moltis is a **local-first persistent agent server** — a single Rust binary that

## 星数曲线

```mermaid
xychart-beta
    title "moltis-org/moltis 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2964 --> 3014
    line [2968, 2970, 2972, 2976, 2978, 2981, 2982, 2985, 2988, 2989, 2991, 2994, 2996, 2997, 2998, 3000, 3002, 3003, 3006, 3010]
```

2026-11-17 2,968 → 2026-12-16 3,010（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `bcb8a6d3bbb6` · [字段定义](../../DATASET.md)*
