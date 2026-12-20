# moltis-org/moltis

⭐ 3,024 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 组织维护

**自托管个人 Agent 服务器：单二进制运行多模型 Agent**

以单个 Rust 二进制交付的本地优先持久化 Agent 服务器，在用户硬件上运行，提供沙箱容器执行（Docker/Podman/Apple Container/WASM）、多 LLM 提供商接入、语音 I/O、跨会话记忆与向量检索，以及 Telegram、Signal、Discord、Teams、Slack、Nostr 等消息渠道接入，支持 MCP 服务器（stdio + HTTP/SSE）与技能系统。面向希望在自有设备上运行个人 Agent 的用户。工作区约 27 万行 Rust、59 个 crate，提供 iOS/Android 客户端与 macOS 桌面应用。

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

- 单二进制交付，沙箱容器内执行每条命令
- 多渠道接入：Telegram/Signal/Discord/Teams/Slack/Nostr 等 9 个渠道 crate
- MCP 服务器（stdio + HTTP/SSE）与 15 个生命周期 hook 事件
- 嵌入式长期记忆：混合向量 + 全文检索，SQLite + FTS

## 适用场景

- 在 Mac Mini/Raspberry Pi/自有服务器上自托管个人 AI 助手
- 通过 Telegram/Discord 等消息渠道与 Agent 交互
- 接入多个 LLM 提供商并统一管理会话、记忆与工具执行

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L113: - **AI Gateway** — Multi-provider LLM support (OpenAI Codex, GitHub Copilot, Local), streaming responses, agent lo
> L130: Moltis is a **local-first persistent agent server** — a single Rust binary that
> L131: sits between you and multiple LLM providers, keeps durable session state, and

## 星数曲线

```mermaid
xychart-beta
    title "moltis-org/moltis 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2974 --> 3028
    line [2978, 2981, 2982, 2985, 2988, 2989, 2991, 2994, 2996, 2997, 2998, 3000, 3002, 3003, 3006, 3010, 3012, 3016, 3019, 3024]
```

2026-11-21 2,978 → 2026-12-20 3,024（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `761a706809ad` · [字段定义](../../DATASET.md)*
