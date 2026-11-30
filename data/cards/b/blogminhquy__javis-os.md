# blogminhquy/javis-os

⭐ 961 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/blogminhquy/javis-os) · [官网](https://javisos.com) · 个人维护 · 中文 README

**自托管的多模型 AI 劳动力编排平台，聚合 15 个模型为持久化智能体**

自托管的 agentic AI 平台：把 Claude Code、ChatGPT（Codex）、Grok Build、OpenRouter、Ollama 等 15 个模型接入为可切换的"大脑"，共享同一套工具箱（MCP Hub、技能、Kanban 任务、循环与提醒、多智能体团队）。核心机制是"模型可换、大脑自有"：记忆、知识、技能、工作流均以 Markdown/SQLite 文件存于本地，兼容 Obsidian，每次学习提交为 git commit 可一键回滚。安装器依赖四个订阅 CLI（claude/codex/agy/grok），并提示订阅账号用于后台运行存在封号风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 provider 接入，Models 页面随时切换且共享记忆与技能
- Second Brain：Obsidian 兼容的 Markdown 知识库，含知识图谱与自学习
- Kanban 任务、循环、提醒与多智能体团队的后台运行能力
- Telegram/Slack/WhatsApp/Zalo 等多渠道聊天机器人接入

## 适用场景

- 在同一套记忆与工具下切换或混用多家模型
- 用自然语言把目标交给后台任务队列并定时汇报
- 为客服渠道搭建共享记忆的多渠道聊天机器人
- 本地 Markdown 知识库随对话自动沉淀为 wiki 与技能

## 场景标签

`多智能体` `工作流自动化` `聊天机器人` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Javis OS turns **Claude, ChatGPT, Gemini, Grok** and the models you choose into one 24/7 workforce on your own machi
> L58: Javis OS is **not** a chatbot. It is a **self-hosted agentic AI** that runs on your own machine or VPS: it reads an
> L112: Pick the brain on the **Models** page and change it whenever you like. Javis supports **15 providers** today.

## 星数曲线

```mermaid
xychart-beta
    title "blogminhquy/javis-os 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 213 --> 1029
    line [350, 371, 380, 401, 490, 513, 281, 714, 738, 743, 755, 764, 816, 826, 830, 839, 849, 853, 855, 884, 894, 906, 920, 926, 931, 956, 961]
```

2026-10-28 350 → 2026-11-30 961（+611）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a9b9d779020e` · [字段定义](../../DATASET.md)*
