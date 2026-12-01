# CoWork-OS/CoWork-OS

⭐ 557 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**开源 AI agent 桌面应用：文件、浏览器、收件箱任务可视化审批执行**

面向 macOS/Windows 的开源 AI agent 桌面应用，可操作文件、文档、浏览器、收件箱与定时任务；提供时间线展示每一步操作，默认 Ask for approval 配置下工作区内自由执行、越界操作（发送/联网/凭据/导出）需用户批准。本地优先：工作区、记忆、技能、历史保存在本机，支持 BYO API key 或本地模型。需 macOS 13+/Apple Silicon 或 64 位 Windows，安装包未签名/notarized。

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

- 时间线逐步展示文件读取、命令与编辑，风险操作弹出审批卡，四种访问配置与硬限制
- 多模型接入：OpenRouter 免 key 登录、ChatGPT 登录、Ollama/LM Studio 本地模型或各家 API key，按会话切换
- Bots 自带记忆/模型/定时计划，可经 Telegram、Slack、Discord、WhatsApp 触达
- 记忆为本地 git 文件夹内的 markdown，可直接读取、编辑、删除；支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置

## 适用场景

- 把一堆发票文件夹变成按供应商汇总的表格文档
- 让 AI 分类、摘要并起草收件箱回复，发送前人工批准
- 定时让 bot 向 Telegram/Slack 发送每日摘要
- 用可接管的可视浏览器做带来源的研究报告

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 505 --> 561
    line [514, 515, 517, 516, 509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 557, 557]
```

2026-10-29 514 → 2026-12-01 557（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f85c0265e039` · [字段定义](../../DATASET.md)*
