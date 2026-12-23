# CoWork-OS/CoWork-OS

⭐ 584 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**本地运行的桌面 AI agent，替代 Claude Cowork 执行文件/邮件/浏览器任务**

面向 macOS 与 Windows 的开源桌面 AI agent 应用：在用户本机运行，操作文件、文档、浏览器、邮箱与定时任务，产出表格、报告等成品文件。关键机制包括时间线展示每步操作、Ask for approval 等访问档案控制风险动作审批、本地 markdown 记忆、Bot 定时任务，以及通过 Telegram/Slack/Discord/WhatsApp 收发消息。模型可自带 API key 或经 Ollama/LM Studio 本地运行。安装包未经 Apple 公证或 Windows 代码签名，首次运行需手动放行。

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

- 本机运行，支持自带 API key 或 Ollama/LM Studio 本地模型
- 时间线可见每步操作，默认 Ask for profile 在越界动作前请求批准
- 支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置
- 通过 WhatsApp/Telegram/Slack/Discord 收发消息的定时 Bot

## 适用场景

- 把一堆发票整理成带汇总的电子表格
- 让 agent 分拣邮件并起草回复，发送前由我批准
- 定时 Bot 每天向 Telegram/Slack 发摘要
- 在本机跑本地模型处理私人文件，数据不出机器

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The free, open-source Claude Cowork alternative that runs on your own machine.
> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 551 --> 587
    line [554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584]
```

2026-11-24 554 → 2026-12-23 584（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `64f3e5924159` · [字段定义](../../DATASET.md)*
