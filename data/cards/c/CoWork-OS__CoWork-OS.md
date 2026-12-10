# CoWork-OS/CoWork-OS

⭐ 570 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地优先的开源 AI agent 桌面应用，可视审批执行任务**

面向 macOS 与 Windows 的开源 AI agent 桌面应用，可操作文件、文档、浏览器、收件箱与定时任务，自带终端、工作台与聊天界面。核心机制是任务时间线与访问配置（Ask for approval / Approve for me / Full access / Custom），默认配置下工作区内自主执行，外发、联网、凭证等操作须人工审批；内存以本地 git 中的 markdown 存储，支持 BYOK 多模型与本地模型。安装依赖 Node.js 24 或官方安装脚本；发布安装包未经 Apple 公证/Windows 签名。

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

- 每步操作在时间线可见，风险步骤须审批卡确认，带硬性限制
- BYOK 接入多家模型供应商，或经 Ollama/LM Studio 跑本地模型
- 内存、工作区、技能与历史保留在本机 markdown/git 文件夹
- 支持从 Hermes Agent、OpenClaw、Claude Code、Cursor 导入配置

## 适用场景

- 让 agent 把文件夹整理成可编辑的表格/文档/报告
- 自动分诊收件箱并起草回复，发送前人工确认
- 搭建定时运行、接入 Telegram/Slack/Discord 的机器人
- 在本地模型上离线运行桌面 agent 任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce
> L62: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 16 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 544 --> 572
    line [546, 547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570]
```

2026-11-11 546 → 2026-12-10 570（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fa7e625d9747` · [字段定义](../../DATASET.md)*
