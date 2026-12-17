# moltis-org/moltis

⭐ 3,016 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 个人维护

**自托管的 Rust 个人 agent 服务器：本地运行、多渠道接入**

单个 Rust 二进制实现的持久化个人 agent 服务器：在用户自己的硬件上运行，密钥不出本机，命令在 Docker/Podman、Apple Container 或 WASM 沙箱中执行。接入多提供方 LLM 并保持跨会话状态，内置语音（8 个 TTS + 7 个 STT 提供方）、向量+全文记忆、MCP 工具、技能系统，以及 Telegram、WhatsApp、Signal、Discord、Teams、Slack 等消息渠道。提供 Web UI、macOS 桌面应用、Android/iOS 客户端；安装脚本一键部署，或用 just/cargo 从源码构建，也可 Docker 运行；低配设备可用 lightweight 特性。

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

- 单 Rust 二进制，无 Node.js/npm 运行时，沙箱化执行
- 多提供方 LLM、8 个 TTS + 7 个 STT、MCP（stdio + HTTP/SSE）
- 向量+全文混合长期记忆与跨会话召回
- 多渠道：Telegram/WhatsApp/Signal/Discord/Teams/Slack/Nostr

## 适用场景

- 在自己硬件上运行持久化个人 AI 助手
- 通过 Telegram/Discord 等聊天渠道与 agent 交互
- 为本地文件与工具提供沙箱化的 agent 执行环境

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
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2966 --> 3016
    line [2970, 2972, 2976, 2978, 2981, 2982, 2985, 2988, 2989, 2991, 2994, 2996, 2997, 2998, 3000, 3002, 3003, 3006, 3010, 3012]
```

2026-11-18 2,970 → 2026-12-17 3,012（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2bdc1c0c9261` · [字段定义](../../DATASET.md)*
