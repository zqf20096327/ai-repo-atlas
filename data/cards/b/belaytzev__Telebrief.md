# belaytzev/Telebrief

⭐ 29 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/belaytzev/Telebrief) · [官网](https://telebrief.ti1orn.com) · 个人维护

**自托管 bot 读取 Telegram 频道并生成 AI 摘要日报**

Telebrief 读取用户的 Telegram 频道（含私聊），用 OpenAI、Anthropic 或本地 Ollama 模型生成摘要，通过用户自己的 Telegram bot 按日程或按需推送 digest。摘要可按频道或按 AI 识别的主题分组，输出语言支持英/俄/西/德/法（默认俄语），超长摘要自动拆分。支持跨频道去重、按频道回看窗口与 prompt 覆盖、可配置的消息过滤链、SQLite/PostgreSQL 可选持久化，并提供可选 MCP 端点供 AI agent 获取摘要。以 Docker 镜像分发，单用户自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI / Anthropic / 本地 Ollama 三类摘要后端
- digest 按频道或主题分组，支持跨频道去重
- 提供可选 MCP 端点，AI agent 可读取摘要
- 可选 SQLite / PostgreSQL 持久化存储原始消息

## 适用场景

- 把订阅的多语言 Telegram 频道整理成每日简报
- 让 AI agent 通过 MCP 获取频道摘要而非直接读 Telegram
- 在私有聊天与频道上自动提取要点并保留消息链接溯源

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14:  Telebrief reads your Telegram channels, in any language, summarizes them with OpenAI, Anthropic or a local Ollama 
> L32: - Can serve digests over an optional MCP endpoint, so AI agents get them without reading Telegram.

## 星数曲线

```mermaid
xychart-beta
    title "belaytzev/Telebrief 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-20", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 28, 29, 29]
```

2026-12-03 26 → 2027-01-01 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6989b869e9c9` · [字段定义](../../DATASET.md)*
