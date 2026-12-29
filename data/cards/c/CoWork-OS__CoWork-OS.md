# CoWork-OS/CoWork-OS

⭐ 591 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的开源桌面 AI agent，处理文件/收件箱/浏览器任务**

面向 macOS 和 Windows 的开源桌面 AI agent 应用，以 MIT 许可发布，自称是 Claude Cowork 的替代品。agent 可在用户本机上操作文件与文档、生成表格/文档/PDF、分拣并起草邮件回复、在可视浏览器中做带来源的研究、运行定时机器人（Telegram/Slack/Discord/WhatsApp），并通过审批卡与时间线展示每一步操作，默认配置下越出工作区的动作需用户批准。模型可自选：粘贴 API key、OpenRouter 免费模型登录、或本地 Ollama/LM Studio。安装提供 curl 脚本、PowerShell 脚本与 npm 全局安装，另含 cowork CLI 与 Linux headless 服务器。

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

- 支持任意模型接入：API key、OpenRouter 免费模型、ChatGPT 登录、本地 Ollama/LM Studio
- 审批卡与访问配置（Ask for approval 等 4 档）控制越界操作
- 记忆以本地 git 文件夹中的 markdown 存储，可读可改
- 支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置

## 适用场景

- 把一堆发票文件夹变成汇总表格并继续修改
- 让 agent 分拣收件箱并起草回复，发送前我审批
- 在本机用 Ollama 本地模型跑定时 Telegram/Slack 机器人
- 从 Hermes/OpenClaw 迁移到桌面端 agent

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L3:  The free, open-source Claude Cowork alternative that runs on your own machine.
> L69: **macOS** (Apple Silicon, macOS 13 or later). No Gatekeeper dialog:

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 554 --> 594
    line [557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587, 588, 591, 591]
```

2026-11-30 557 → 2026-12-29 591（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `37c9d0fb03d4` · [字段定义](../../DATASET.md)*
