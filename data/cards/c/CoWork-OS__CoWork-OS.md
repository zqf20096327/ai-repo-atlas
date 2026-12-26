# CoWork-OS/CoWork-OS

⭐ 587 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**开源桌面 AI agent 应用：本机运行，任意模型，可替代 Claude Cowork**

面向 macOS 与 Windows 的 Electron 桌面 AI agent 应用，在用户本机执行文件处理、文档/表格生成、浏览器研究、收件箱分拣、定时 bot、3D 资产生成等任务。模型接入采取自带 API key（OpenAI/Anthropic/Gemini/OpenRouter/Groq 等）或本地 Ollama/LM Studio 的方式，并可通过 WhatsApp、Telegram、Slack、Discord 收发消息。安全机制包括任务时间线可视化、访问档位（默认 Ask for approval）、工作区外操作的审批卡、AES-256 密钥加密与混合后量子密钥交换。安装提供脚本、npm 包、DMG/EXE 及 Linux headless server；安装包未经 Apple 公证或 Windows 签名。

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

- 每步操作在时间线可见，工作区外动作需审批卡确认
- 自带 API key 或本地 Ollama/LM Studio，逐对话切换模型
- 生成可编辑的文件（表格/文档/网页/PDF）并自动检查
- 可导入 Hermes Agent、OpenClaw、Claude Code、Cursor 的既有配置

## 适用场景

- 把一堆发票整理成带汇总的电子表格并继续迭代修改
- 让 bot 定时向 Telegram/Slack/Discord 发晨报，出范围前先询问
- 在可观察的浏览器窗口中做带来源的研究报告
- 分拣收件箱并起草回复，发送前人工批准

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L54: |**Any model you choose, switch any time**|OpenRouter sign-in with free models, ChatGPT sign-in, local Ollama or LM

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 551 --> 590
    line [554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579, 580, 581, 584, 585, 586, 587]
```

2026-11-27 554 → 2026-12-26 587（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `06ee28e1b417` · [字段定义](../../DATASET.md)*
