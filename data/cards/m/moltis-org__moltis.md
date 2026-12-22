# moltis-org/moltis

⭐ 3,031 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 组织维护

**自托管的 Rust 个人 AI agent 服务器：单二进制、沙箱执行**

以单个 Rust 二进制形态运行的持久化个人 agent 服务器，用户在自己硬件上部署，密钥不离开本机，每条命令在 Docker/Podman/Apple Container/WASM 沙箱中执行。内置多 LLM provider 接入、语音 STT/TTS、向量+全文混合记忆、MCP 工具、定时调度，以及 Telegram/Signal/Discord/Slack/Teams/Nostr 等多个消息渠道接入。工作区约 27 万行 Rust 代码分 59 个 crate，提供 iOS/Android 客户端与 macOS 桌面应用。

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

- 单二进制运行，无需 Node.js/npm 运行时，支持 Raspberry Pi 等受限设备的 lightweight feature
- 沙箱执行：Docker/Podman + Apple Container + WASM，unsafe 代码隔离在 FFI 与 WASM 边界
- 多渠道接入：Telegram、WhatsApp、Signal、Discord、Slack、Teams、Matrix、Nostr 与 Web UI
- 内置 STT/TTS（8 TTS + 7 STT providers）、长期记忆、MCP（stdio + HTTP/SSE）与技能系统

## 适用场景

- 在自己的 Mac Mini/服务器上部署一个不经过云中继的个人 AI 助手
- 通过 Telegram/Discord/WhatsApp 等聊天工具随时访问同一个持久 agent
- 需要审计安全面的小型 agent 服务器（安全设计、签名发布、沙箱隔离）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: # Moltis — A secure persistent personal agent server in Rust
> L130: Moltis is a **local-first persistent agent server** — a single Rust binary that
> L114: - **Communication** — Web UI with command-palette agent prompts and Markdown copy/export, Telegram, Signal, Micros

## 星数曲线

```mermaid
xychart-beta
    title "moltis-org/moltis 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2978 --> 3035
    line [2982, 2985, 2988, 2989, 2991, 2994, 2996, 2997, 2998, 3000, 3002, 3003, 3006, 3010, 3012, 3016, 3019, 3024, 3027, 3031]
```

2026-11-23 2,982 → 2026-12-22 3,031（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9949543c2b2a` · [字段定义](../../DATASET.md)*
