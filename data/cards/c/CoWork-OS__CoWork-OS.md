# CoWork-OS/CoWork-OS

⭐ 594 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**本地运行的免费开源桌面 AI 代理，Claude Cowork 的替代**

面向 macOS 和 Windows 的开源桌面 AI 代理应用：在本机上以用户自选的模型（OpenAI、Anthropic、Gemini、OpenRouter API key 或 Ollama/LM Studio 本地模型）执行任务，操作文件、文档、浏览器、收件箱和定时机器人。关键机制包括行动时间线可视化、访问配置文件（Ask for approval 等）在动作离开工作区前请求批准、本地 markdown git 存储的记忆、WhatsApp/Telegram/Slack/Discord 消息接入。提供 CLI 与 Linux 服务器部署；计算机使用等功能在 Linux 上不可用。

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

- 动作时间线可见，风险操作以批准卡片等待用户确认
- 支持 API key、OpenRouter 免费登录、ChatGPT 登录或本地 Ollama/LM Studio 模型，按会话切换
- 记忆为本地 git 文件夹中的 markdown，可读写并与 Obsidian/Git/Notion 关联
- 支持从 Hermes、OpenClaw、Claude Code、Cursor 导入配置

## 适用场景

- 让代理整理文件夹并生成电子表格等成品文件
- 分类、摘要收件箱邮件并起草回复，发送前需人工批准
- 运行定时 Telegram/Slack/Discord 机器人做定时汇总
- 全程使用本地模型保持数据不出本机

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L54: |**Any model you choose, switch any time**|OpenRouter sign-in with free models, ChatGPT sign-in, local Ollama or LM
> L111: 4. **Watch and approve.** The timeline shows each step. Work inside the workspace runs on its own; anything that s

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 556 --> 597
    line [559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587, 588, 591, 592, 594]
```

2026-12-02 559 → 2026-12-31 594（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c4dc1607e673` · [字段定义](../../DATASET.md)*
