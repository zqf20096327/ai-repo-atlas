# moltis-org/moltis

⭐ 3,002 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/moltis-org/moltis) · [官网](https://moltis.org) · 个人维护

**自托管个人 agent 服务器：单二进制运行多渠道 AI 助手**

Rust 编写的本地优先持久化 agent 服务器，单二进制运行于用户自有硬件。核心机制包括容器化沙箱执行（Docker/Apple Container/WASM）、多 LLM provider 接入与流式 agent 循环、SQLite+向量混合的长期记忆与跨会话召回、语音 I/O（8 个 TTS + 7 个 STT provider），以及 Telegram/Signal/Discord/Slack/Teams/WhatsApp/Matrix 等通信渠道接入。MCP 支持 stdio 与 HTTP/SSE，含密钥加密保险库与认证体系。源码构建需 just 与 Node.js（Tailwind CSS）。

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

- 单 Rust 二进制，沙箱容器内执行所有命令
- 多 provider LLM 接入，内嵌 STT/TTS 语音输入输出
- SQLite+FTS+向量混合记忆与跨会话召回
- MCP 服务器接入（stdio + HTTP/SSE）与 15 个生命周期 hook

## 适用场景

- 在自己的服务器上自托管个人 AI 助手，密钥不出本机
- 通过 Telegram/Discord 等消息渠道与 agent 交互
- 需要定时任务、调度与邮件集成的个人自动化

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: # Moltis — A secure persistent personal agent server in Rust
> L111: - **AI Gateway** — Multi-provider LLM support (OpenAI Codex, GitHub Copilot, Local), streaming responses, agent lo
> L125: Moltis is a **local-first persistent agent server** — a single Rust binary that

## 星数曲线

```mermaid
xychart-beta
    title "moltis-org/moltis 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 2955 --> 3006
    line [2959, 2961, 2968, 2970, 2972, 2976, 2978, 2981, 2982, 2985, 2988, 2989, 2991, 2994, 2996, 2997, 2998, 3000, 3002, 3002]
```

2026-11-14 2,959 → 2026-12-13 3,002（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8c47dd1efb3b` · [字段定义](../../DATASET.md)*
