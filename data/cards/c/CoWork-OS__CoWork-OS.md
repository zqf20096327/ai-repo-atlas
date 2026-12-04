# CoWork-OS/CoWork-OS

⭐ 562 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**开源 AI 桌面 Agent：可审批地操作文件、浏览器、收件箱与定时任务**

CoWork OS 是一个面向 macOS/Windows 的开源 AI agent 桌面应用，用于让 agent 实际完成工作：处理文件与文档、操作可见浏览器、整理收件箱、运行带记忆的定时 bot，并支持 Telegram/Slack/Discord/WhatsApp 通道接入。默认「Ask for approval」档案下，工作区内自由执行，越出工作区（发送、网络、凭据、导出）需逐步审批，时间线展示每个步骤。本地优先：API key、工作区、记忆（本地 git 中的 markdown）、历史均留在本机；接入 OpenAI/Anthropic/Gemini/OpenRouter 或经 Ollama/LM Studio 运行本地模型。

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

- 时间线逐步可见 + 审批卡：每个越界动作先询问
- 四种访问档案与硬性限制，审批后仍受限
- 产物在聊天旁打开可编辑（表格/文档/网页/PDF）
- 可导入 Hermes/OpenClaw/Claude Code/Cursor 的既有配置

## 适用场景

- 让 agent 把一堆发票整理成带汇总的电子表格
- 自动分类邮件并起草回复，发送前由我确认
- 定时 bot 每早向 Telegram/Slack 推送摘要
- 在本机用 Ollama 本地模型处理文件与代码任务

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 504 --> 567
    line [516, 509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562]
```

2026-11-01 516 → 2026-12-04 562（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `a0a3e8a2ec0c` · [字段定义](../../DATASET.md)*
