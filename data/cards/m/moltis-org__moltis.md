# moltis-org/moltis

⭐ 3,041 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 个人维护

**自托管的持久个人 AI 代理服务器：一个 Rust 二进制，沙箱运行、多渠道接入**

以单个 Rust 二进制交付的本地优先个人代理服务器：内置 agent 循环、多 LLM provider 接入、沙箱化工具执行（Docker/Podman/Apple Container/WASM）、长期记忆与跨会话召回、语音 I/O、定时任务，以及 Telegram/WhatsApp/Discord/Teams/Signal/Slack 等消息渠道。安全机制包括密码+Passkey+API key 认证、加密存储 vault、SSRF 防护与制品签名验证。提供一键安装脚本、macOS 桌面应用与 Android/iOS 客户端；从源码构建需 just 与 Node.js（Tailwind CSS），并提供轻量特性集适配树莓派等受限设备。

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

- 单二进制、59 个 Rust workspace crate、~270K LoC 的模块化架构
- 沙箱化工具执行（Docker/Podman + Apple Container + WASM）与 Hook 门控
- 8 个 TTS + 7 个 STT provider 的语音 I/O，Telegram/WhatsApp/Discord/Teams 等多渠道
- MCP 服务器支持（stdio + HTTP/SSE）与 OpenClaw 会话导入

## 适用场景

- 在自己硬件上自托管个人 AI 助手，密钥不出本机
- 通过 Telegram/Discord/Teams 等渠道随时与代理对话
- 接入 MCP 工具扩展代理能力并用定时任务自动化流程
- 在树莓派等低配设备上运行轻量版代理服务器

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: # Moltis — A secure persistent personal agent server in Rust
> L113: - **AI Gateway** — Multi-provider LLM support (OpenAI Codex, GitHub Copilot, Local), streaming responses, agent lo
> L131: Moltis is a **local-first persistent agent server** — a single Rust binary that

## 星数曲线

```mermaid
xychart-beta
    title "moltis-org/moltis 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2986 --> 3046
    line [2991, 2994, 2996, 2997, 2998, 3000, 3002, 3003, 3006, 3010, 3012, 3016, 3019, 3024, 3027, 3031, 3033, 3032, 3033, 3035, 3038, 3039, 3041, 3041]
```

2026-12-02 2,991 → 2026-12-31 3,041（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d7ce5a0b7ab1` · [字段定义](../../DATASET.md)*
