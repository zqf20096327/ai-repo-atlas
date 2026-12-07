# CoWork-OS/CoWork-OS

⭐ 565 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地优先的桌面 AI agent 应用，可视化审批执行步骤**

面向 macOS 与 Windows 的开源 AI agent 桌面应用，可操作文件、文档、浏览器、收件箱与定时任务；支持通过 API key、OpenRouter 登录或 Ollama 本地模型接入多家模型服务，并可通过 WhatsApp/Telegram/Slack/Discord 与之交互。核心机制是时间线可视化与访问配置档（默认 Ask for approval），agent 在工作区内自由运行、离开工作区的动作（发送、联网、凭据、导出）均需人工审批。工作区、记忆与历史保存在本机。安装提供脚本、npm 包与 GitHub Releases 安装包。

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

- 时间线展示每个文件读取、命令与编辑，访问配置档决定哪些动作需审批
- 多模型接入：API key、OpenRouter 免 key 免费模型、本地 Ollama/LM Studio
- 本地 git 文件夹存储的可读写记忆（markdown）
- 支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置

## 适用场景

- 让 agent 把文件夹里的发票整理成可编辑的电子表格
- 收件箱自动分拣、摘要并起草回复，发送前人工确认
- 定时 bot 向 Telegram/Slack/Discord 推送晨报
- 在可见浏览器窗口中让 agent 做调研并返回带来源的报告

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 504 --> 570
    line [509, 539, 544, 546, 547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563, 565, 565]
```

2026-11-07 509 → 2026-12-07 565（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4e17430e1e65` · [字段定义](../../DATASET.md)*
