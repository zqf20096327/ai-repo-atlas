# blogminhquy/javis-os

⭐ 1,004 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/blogminhquy/javis-os) · [官网](https://javisos.com) · 个人维护 · 中文 README

**自托管多模型 AI 工作队编排平台：可换模型、保留记忆**

自托管的 agentic AI 平台，将 Claude、ChatGPT、Gemini、Grok 等 15 个 provider 统一接入本地机器或 VPS，每个 AI 协作者有独立角色并共享记忆、工具与 MCP 连接。核心机制是'模型可换、大脑自有'：对话、记忆、技能、agent、工作流均以 Markdown/SQLite 文件形式存放在用户机器上，更换模型时保留全部积累。支持语音交互、Kanban 后台任务、定时循环、多渠道聊天机器人，学习过程以 git commit 记录可一键撤销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 provider 接入，可在 Models 页随时切换并保留全部记忆与技能
- Second Brain 为 Obsidian 兼容的 Markdown 知识库，附知识图谱与自学式记忆蒸馏
- Kanban 任务、定时循环、多 agent 团队协作与并行子 agent
- MCP 连接中心带三档权限强制执行；Telegram/Slack/WhatsApp/Zalo 多渠道接入

## 适用场景

- 搭建不绑定单一厂商的个人 AI 工作队，随时切换到新模型
- 让 AI 协作者在后台定时执行任务并通过 Telegram 汇报
- 把面向客户的聊天机器人部署到 WhatsApp/Messenger 等多渠道
- 用本地 Ollama 模型处理隐私笔记，数据不出本机

## 场景标签

`多智能体` `工作流自动化` `聊天机器人` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Javis OS turns **Claude, ChatGPT, Gemini, Grok** and the models you choose into one 24/7 workforce on your own machi
> L58: Javis OS is **not** a chatbot. It is a **self-hosted agentic AI** that runs on your own machine or VPS: it reads an
> L106: > 💡 **The philosophy: capability lives in Javis, not in the model.** Every brain gets the same toolbox through one

## 星数曲线

```mermaid
xychart-beta
    title "blogminhquy/javis-os 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 209 --> 1076
    line [513, 281, 714, 738, 743, 755, 764, 816, 826, 830, 839, 849, 853, 855, 884, 894, 906, 920, 926, 931, 956, 961, 976, 987, 997, 1004]
```

2026-11-02 513 → 2026-12-06 1,004（+491）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `678dc8dda358` · [字段定义](../../DATASET.md)*
