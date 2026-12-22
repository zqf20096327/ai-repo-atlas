# CoWork-OS/CoWork-OS

⭐ 581 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的桌面 AI agent 应用，替用户完成文件/邮件/浏览器等实际任务**

开源的 Claude Cowork 替代品：运行在 macOS/Windows 上的桌面 agent 应用，可操作本地文件、文档、浏览器、收件箱与定时任务，生成可编辑的表格/文档/PDF 等 finished files。通过 API key 或 OpenRouter 登录、ChatGPT 登录接入云端模型，或经 Ollama/LM Studio 运行本地模型；可通过 WhatsApp/Telegram/Slack/Discord 与 agent 交互并调度定时 bot。核心机制包括时间线可视化每步操作、访问配置档（默认 Ask for approval：工作区内自由执行、离开工作区需确认）与硬性限制；工作区、记忆、技能与历史保存在本机。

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

- 默认 Ask for approval 配置：工作区内自主执行，发送/联网/凭证等操作先请求确认
- 多模型接入：OpenAI/Anthropic/Gemini/OpenRouter/Groq API key、OpenRouter 免费模型、Ollama/LM Studio 本地模型
- 记忆以本地 git 文件夹中的 markdown 存储，可读取编辑
- 支持从 Hermes/OpenClaw/Claude Code/Cursor 导入设置与技能

## 适用场景

- 把一文件夹发票自动整理成汇总表格并在聊天旁打开编辑
- 让 agent 分拣收件箱、起草回复，发送前需人工确认
- 定时 bot 向 Telegram/Slack/Discord 推送晨报
- 本地方案下保持工作区与记忆不出本机

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce
> L49: |**Any model you choose, switch any time**|OpenRouter sign-in with free models, ChatGPT sign-in, local Ollama or LM

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 552 --> 583
    line [554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581]
```

2026-11-23 554 → 2026-12-22 581（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3b374f029bd5` · [字段定义](../../DATASET.md)*
