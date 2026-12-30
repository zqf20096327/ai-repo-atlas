# cosmicstack-labs/mercury-agent

⭐ 4,395 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cosmicstack-labs/mercury-agent) · [官网](https://mercuryagent.sh/) · 组织维护 · 中文 README

**自托管个人 AI agent：多渠道触达，带权限与预算管控**

运行在用户自己电脑上的常驻 AI agent：可通过 CLI、桌面应用（Tauri）、iOS/Android 应用及 Telegram、WhatsApp、Discord、Slack、Signal 等渠道访问同一 agent 与记忆。工具覆盖文件、shell、git/GitHub、网页、Gmail/Drive/Docs、MCP 服务器；内置权限模式（Auto/Ask Me/Allow All）、提示注入防御、每日 token 预算、Second Brain 记忆（SQLite 存储）、定时 Bots 与调度看板。支持 15+ 模型提供商或 Mercury Cloud，支持自动回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种权限模式与提示注入防御、shell 黑名单、SSRF 防护等常驻安全机制
- 15+ 模型提供商接入，含自动回退、prompt caching 与每日 token 预算
- Second Brain 本地记忆（SQLite），可查看、编辑、清除
- 多渠道同一 agent：CLI、桌面、手机 QR 配对、聊天应用内置接入

## 适用场景

- 在自己电脑上运行一个 24/7 常驻、可从手机和聊天软件访问的个人 agent
- 让 agent 操作文件、shell、git 并在测试通过后才报告完成
- 通过定时 Bots 执行研究、写作等周期性任务并控制每日 token 开销
- 接入 MCP 服务器、Google Workspace 等工具扩展 agent 能力

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11:  Your own AI agent, running on your own computer, reachable from every screen you have.
> L42: |🖥️ **Everywhere you are**|One agent, one memory, on **Mercury Desktop** (macOS, Windows, Linux), **iPhone and Andr
> L47: |💸 **Your models, your budget**|15+ providers (Anthropic, OpenAI, Gemini, DeepSeek, Grok, Bedrock, OpenRouter, Olla

## 星数曲线

```mermaid
xychart-beta
    title "cosmicstack-labs/mercury-agent 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4048 --> 4426
    line [4079, 4080, 4086, 4100, 4103, 4102, 4103, 4104, 4113, 4114, 4118, 4119, 4221, 4291, 4326, 4328, 4332, 4337, 4336, 4339, 4346, 4360, 4365, 4377, 4395]
```

2026-12-01 4,079 → 2026-12-30 4,395（+316）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ec117472e994` · [字段定义](../../DATASET.md)*
