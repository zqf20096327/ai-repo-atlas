# CoWork-OS/CoWork-OS

⭐ 570 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/CoWork-OS/CoWork-OS) · [官网](https://coworkosapp.com) · 组织维护 · 中文 README

**本地优先的开源 AI 桌面 Agent，代用户完成文件/邮件/浏览器任务**

面向 macOS/Windows 的开源桌面应用，Agent 可操作本地文件、生成文档表格、控制可见浏览器、整理收件箱并运行定时 Bot。核心机制是任务时间线逐步展示操作，默认“Ask for approval”档案下工作区外动作（发送、联网、凭据、导出）需用户审批；模型通过自带 API key、OpenRouter 登录或本地 Ollama/LM Studio 接入，工作区、记忆与历史保留在本地。提供 DMG/EXE 安装包与 npm 全局安装，Linux 支持无头服务器部署。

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

- 任务时间线逐步展示每个文件读取、命令与编辑，风险步骤等待审批
- 记忆为本地 git 文件夹中的明文 markdown，可读改删
- 支持 OpenRouter、ChatGPT 登录、API key 与本地 Ollama/LM Studio 多模型切换
- 支持从 Hermes/OpenClaw/Claude Code/Cursor 导入配置与 MCP servers

## 适用场景

- 让 Agent 批量整理文件并生成带汇总的表格
- 让 Agent 分拣邮件并起草回复，发送前由我确认
- 通过 Telegram/Slack/Discord 部署带定时任务的 Bot
- 用本地模型在离线环境下运行桌面 Agent

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: CoWork OS is a free, open-source AI agent desktop app for macOS and Windows that does real work for you: files, doc
> L43: |**See every step, approve the risky ones**|The timeline shows each file read, command and edit as it happens. Acce

## 星数曲线

```mermaid
xychart-beta
    title "CoWork-OS/CoWork-OS 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 545 --> 572
    line [547, 549, 550, 551, 553, 554, 555, 557, 559, 561, 562, 563, 565, 568, 570, 570]
```

2026-11-12 547 → 2026-12-11 570（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0cd2a6667c59` · [字段定义](../../DATASET.md)*
