# nullclaw/nullclaw

⭐ 8,262 · Zig · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nullclaw/nullclaw) · [官网](https://nullclaw.io) · 组织维护 · 中文 README

**Zig 编写的自主 AI 助手基础设施，678KB 单二进制运行于边缘设备**

用 Zig 编写的静态单二进制 AI 助手基础设施：678 KB 体积、约 1 MB 峰值内存、毫秒级启动，可运行于 ARM/x86/RISC-V 的廉价开发板。面向需要在边缘或本地部署自主 agent 的开发者：内置 50+ 模型 provider（OpenRouter、Anthropic、Ollama 等）、19 个消息渠道（Telegram、Signal、Lark/飞书等）、35+ 工具、10 种记忆引擎与多层沙箱。所有子系统为 vtable 接口可替换。构建要求 Zig 0.16.0 精确版本，另提供 Homebrew 安装与 Docker Compose 运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 678 KB 静态二进制，约 1 MB 峰值内存，<2 ms 启动
- 50+ provider、19 消息渠道、35+ 工具、10 种记忆引擎
- 全子系统 vtable 接口，配置即可替换实现
- 多层安全：配对码、沙箱（Landlock/Firejail/Bubblewrap/Docker）、ChaCha20-Poly1305 加密密钥

## 适用场景

- 在树莓派等低配开发板上跑一个自主 AI 助手
- 通过 Telegram/Signal 等消息渠道接入自己的 AI agent
- 用 SQLite 混合检索（FTS5+向量）搭建带记忆的助手
- 以 Docker Compose 在本地容器化运行

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: The smallest fully autonomous AI assistant infrastructure — a static Zig binary that fits on any $5 board, boots in
> L223: |**AI Models**|`Provider`|50+ providers (OpenRouter, Anthropic, OpenAI, Azure OpenAI, Gemini, Vertex AI, Ollama, V
> L224: |**Channels**|`Channel`|CLI, Telegram, Signal, Discord, Slack, iMessage, Matrix, WhatsApp, Webhook, IRC, Lark/Feis

## 星数曲线

```mermaid
xychart-beta
    title "nullclaw/nullclaw 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 8226 --> 8265
    line [8229, 8233, 8234, 8237, 8236, 8234, 8236, 8240, 8243, 8244, 8245, 8244, 8245, 8246, 8247, 8249, 8248, 8250, 8249, 8253, 8255, 8254, 8257, 8256, 8261, 8262]
```

2026-11-18 8,229 → 2026-12-17 8,262（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `a2380ba6ebf7` · [字段定义](../../DATASET.md)*
