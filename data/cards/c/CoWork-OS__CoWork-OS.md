# CoWork-OS/CoWork-OS

⭐ 586 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护

**开源桌面 AI agent 应用：在本机用任意模型处理文件、邮件、浏览器任务**

面向 macOS 与 Windows 的开源桌面 AI agent 应用，作为 Claude Cowork 的替代品，在用户本机执行文件处理、文档生成、邮件分拣草拟、浏览器研究、定时机器人、3D 建模（Meshy）、代码操作等任务。机制上带时间线可视化、审批卡（Ask for approval 等 4 种访问配置）、本地 git 存储的 markdown 记忆、MCP 集成、混合后量子密钥交换与 AES-256 加密。支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置。提供安装包、npm 全局包、CLI 与 Linux headless 服务器。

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

- 支持 OpenRouter/ChatGPT 登录、本地 Ollama/LM Studio 或多家 API key，可按对话切换模型
- 审批卡与访问配置：工作区内自主运行，离开工作区的动作等待用户确认
- 记忆为本地 git 文件夹中的可编辑 markdown，可链接 Obsidian/Git/Notion
- 支持 Telegram/Slack/Discord/WhatsApp 消息渠道与定时机器人

## 适用场景

- 把文件夹里的发票自动整理成带汇总的电子表格
- 让 agent 分拣邮件并草拟回复，发送前由我批准
- 用可见浏览器窗口做研究并拿到带来源的报告
- 定时让机器人向 Telegram/Slack 推送晨间摘要

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L46: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 551 --> 588
    line [554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585]
```

2026-11-25 554 → 2026-12-24 585（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `50c02c28a1c2` · [字段定义](../../DATASET.md)*
