# CoWork-OS/CoWork-OS

⭐ 585 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地运行的桌面 AI agent，Claude Cowork 开源替代**

面向 macOS 与 Windows 的开源桌面 AI agent 应用，在本机执行文件处理、文档表格生成、浏览器研究、邮件分拣起草与定时 bot 等任务。模型可自选：粘贴 API key、OpenRouter 登录或经 Ollama/LM Studio 运行本地模型。关键机制包括时间线可视化每步操作、访问档位（默认 Ask for approval）在工作区外动作前请求确认、本地 git 存储的 markdown 记忆、以及从 Hermes/OpenClaw/Claude Code/Cursor 导入既有配置。安装器未经公证或代码签名。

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

- 每个动作实时可见，工作区外操作（发送/网络/凭据）先经审批卡确认
- 多模型接入：OpenRouter 免 key 免费模型、ChatGPT 登录、Ollama/LM Studio 本地模型、各家 API key
- 支持 Telegram/Slack/Discord/WhatsApp 频道接入的定时 bot
- 记忆以本地 git 文件夹中的 markdown 存储，可读可改可删

## 适用场景

- 把一堆发票文件整理成带汇总的电子表格
- 让 agent 分拣邮箱并起草回复，发送前逐条批准
- 在可视浏览器窗口里跑调研并回收带来源的报告
- 给 bot 排程，每天定时在 Telegram/Slack 发摘要

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce
> L95: 2. **Pick a model.** Choose **Continue with OpenRouter** for free models with no API key to copy (from 0.5.61), sig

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b23924961ba6` · [字段定义](../../DATASET.md)*
