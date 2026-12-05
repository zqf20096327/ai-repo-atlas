# CoWork-OS/CoWork-OS

⭐ 563 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地优先的开源 AI 代理桌面应用：执行文件、邮件、浏览器等实际任务**

面向 macOS 与 Windows 的开源桌面应用，代理可操作本地文件与文档、控制可见浏览器窗口、整理邮箱草拟回复、按计划运行 bot，任务通过时间线逐步展示，默认 Ask for approval 配置下越出工作区的操作（发送、联网、凭据）需人工批准。接入 OpenRouter、ChatGPT 登录、API key 或本地 Ollama/LM Studio 模型；工作区、记忆、历史保存在本机，记忆为本地 git 目录中的 markdown；支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置，提供 cowork CLI 与 Linux 无头服务器。安装包未经 Apple 公证或 Windows 代码签名。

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

- 审批卡机制：发送/联网/凭据等出工作区操作先批准再执行
- 多模型接入：OpenRouter 免 key 模型、ChatGPT 登录、API key、本地 Ollama/LM Studio
- 可读可编辑的本地 markdown 记忆（git 文件夹存储）
- 从 Hermes/OpenClaw/Claude Code/Cursor 导入记忆、技能、MCP 与定时任务

## 适用场景

- 让代理把文件夹里的发票整理成带汇总的表格
- 邮箱由 AI 分类、起草回复，发送前逐条批准
- 给 Telegram/Slack/Discord 挂一个定时汇报的 bot
- 在桌面应用里跑本地模型处理文档与代码任务

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 504 --> 568
    line [516, 509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563]
```

2026-11-02 516 → 2026-12-05 563（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bd0e9b06985b` · [字段定义](../../DATASET.md)*
