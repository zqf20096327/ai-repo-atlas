# CoWork-OS/CoWork-OS

⭐ 580 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**开源桌面 AI agent：本机运行、自选模型执行文件/邮件/浏览器任务**

Electron 桌面应用，面向 macOS 与 Windows，在用户本机运行 AI agent，操作文件、文档、浏览器、邮箱与定时任务。关键机制包括访问配置档（Ask for approval 等四档）决定哪些步骤需人工批准、时间线展示每一步操作、本地 git 目录存储可编辑的记忆，以及通过 WhatsApp/Telegram/Slack/Discord 收发消息的定时 bot。模型接入采用自带 API key 或本地模型方式；安装需 macOS 13+/Node.js 24，安装包未经 Apple 公证或 Windows 签名。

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

- 四档访问配置档与硬限制控制 agent 权限，每个动作实时可见
- 本地 Ollama/LM Studio、OpenRouter 免登录、ChatGPT 登录或各家 API key 均可切换
- 记忆以纯 markdown 存于本地 git 文件夹，可读改删
- 支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置，可经 ACP 调用既有 agent

## 适用场景

- 把文件夹里的发票整理成带汇总的表格并直接编辑
- 邮箱分诊、总结与起草回复，发送前逐条批准
- 定时 bot 在 Telegram/Slack/Discord 发晨报摘要
- 可视化浏览器里做调研并输出带来源的报告

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source alternative to Claude Cowork: an AI agent desktop app for macOS and Windows that d
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 551 --> 581
    line [553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 571, 572, 574, 575, 577, 579]
```

2026-11-19 553 → 2026-12-18 579（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e02ebe0d0b16` · [字段定义](../../DATASET.md)*
