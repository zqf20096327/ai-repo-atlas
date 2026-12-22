# crisandrews/claude-whatsapp

⭐ 22 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/crisandrews/claude-whatsapp) · [官网](https://github.com/crisandrews/claude-whatsapp#quick-setup) · 个人维护

**把 WhatsApp 号接入 Claude Code 的消息通道插件**

面向 Claude Code 用户的 WhatsApp 通道插件：通过 QR 扫码或配对码绑定 WhatsApp 号码，将消息转给 Claude Code 并回发回复。提供三类访问控制（pairing/allowlist/disabled）、群组 mention 门控、按聊天隔离的历史作用域、权限中继（工具调用在手机上批准）、本地 Whisper 语音转录、媒体文件自动下载、消息索引与导出，共暴露 54 个 MCP 工具。需 Node.js v18+，以 Claude Code 插件市场方式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QR 扫码/配对码绑定 WhatsApp，支持 headless 服务器
- 访问控制：allowlist、群组 requireMention、按聊天历史隔离、owner 跨聊天读取
- 权限中继：Claude 工具调用请求发到 WhatsApp，用 👍 反应或回复批准
- 本地 Whisper 语音转录（99+ 语言），可选 Groq/OpenAI 云端转录

## 适用场景

- 在手机 WhatsApp 上直接与自己的 Claude Code agent 对话
- 通过 WhatsApp 远程批准 agent 的工具调用
- 管理消息历史检索、全文搜索与聊天导出

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L21: This plugin fills that gap. It connects your WhatsApp number directly to Claude Code, turning it into a fully funct
> L200: The plugin exposes **54 MCP tools** across 12 categories. Each entry below is a single tool — see the docs for arg

## 星数曲线

```mermaid
xychart-beta
    title "crisandrews/claude-whatsapp 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 22, 22]
```

2026-11-23 20 → 2026-12-22 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9deba9d0c7aa` · [字段定义](../../DATASET.md)*
