# Fanzy27/AnywhereAI

⭐ 327 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Fanzy27/AnywhereAI) · 个人维护 · 中文 README

**自托管个人 AI 工作台：跨设备调度编程 Agent 并汇总交付**

开源、自托管的个人 Agent 平台，由 Server（建议部署在 24/7 Linux 主机）与桌面/移动客户端组成。监控 Gmail、Outlook、IMAP、飞书、Slack、Telegram、微信等来源，将任务派发给多台设备上的编程 Agent（Claude Code、Codex、Cursor 等），完成的交付物回收到 Inbox 供审阅与批准，并以纯 Markdown 作为数据源、Postgres/pgvector 仅作索引，跨设备同步。安全机制包括只读监控、按 Agent 与设备的分级权限、AES-256-GCM 静态加密与 sealed/ 隐私目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chief 与 Project Bot 路由机制，交付物回 Inbox 审阅，Agent 不能自行勾销待办
- 只读 Gmail/Outlook/IMAP 与飞书/Lark、Slack、Discord、Telegram、微信 来源监控及 API 推送接入
- 纯 Markdown 为源，5 层 commit() 校验、3 方合并、一键撤销与 sealed/ 隐私隔离
- 跨 macOS/Windows/Linux/iOS/Android 客户端，QR 配对、加密 MCP 注册表

## 适用场景

- 把邮件、群聊中的任务自动派发给多台设备上的编程 Agent
- 在手机上远程审批 Agent 交付物并管理个人知识库
- 在自有 VPS 上自托管 24/7 个人服务器与 Markdown 保险库

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L12:  Open-source, self-hosted personal agent platform.
> L35: - **Multi-Agent &amp; Multi-Device** — Unified chat + side Inspector (files, Git diff, subagents, terminal, browser
> L47: |**Server**|Recommended on a **24/7 Linux host** (or bundled locally in the desktop app for single-machine use)|Run

## 星数曲线

```mermaid
xychart-beta
    title "Fanzy27/AnywhereAI 星数(近 22 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 359
    line [7, 22, 51, 73, 81, 96, 106, 125, 138, 160, 193, 210, 223, 240, 259, 275, 290, 313, 322, 325, 327, 327]
```

2026-12-06 7 → 2027-01-02 327（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `d7bdb2236b0a` · [字段定义](../../DATASET.md)*
