# Fanzy27/AnywhereAI

⭐ 160 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Fanzy27/AnywhereAI) · 组织维护 · 中文 README

**自托管的个人 AI 工作区：统一调度多台设备上的编码 agent**

AnywhereAI 是一个开源、自托管（Apache 2.0）的个人 agent 平台，由 Server 与多端客户端组成。它监视用户选定的邮件与聊天源（Gmail、Outlook、IMAP、飞书、Slack、Discord、Telegram、微信及自定义 HTTP 摄入端点），将任务经 Chief 与 Project Bot 分派到各电脑和 SSH 服务器上的编码 agent，完成的工件以验收卡片形式回到统一 Inbox 审阅。项目、待办、日历、笔记以纯 Markdown 文件为唯一事实来源，Postgres 与 pgvector 仅作搜索与同步索引；支持桌面（macOS/Windows/Linux）、iOS/Android 客户端与 24/7 服务器部署。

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

- 开箱适配 6 个编码 agent（Claude Code、OpenAI Codex、Cursor、Antigravity、DSH、CodeBuddy），理论上兼容 ACP 协议的 CLI agent
- 统一 Inbox 验收机制：agent 不可直接勾销待办，须提交含报告/截图/文件的验收卡片供审批
- 纯 Markdown vault 为事实来源，5 层校验门、变更集一键撤销、sealed/ 目录对 agent 隔离
- 支持桌面、移动、SSH 多机 relay 及每源分级自主权（L1 确认/L2 仅记录/L3 结构化更新）

## 适用场景

- 把邮件/群聊中的任务自动路由到对应项目的编码 agent
- 在手机上审批 agent 在 GPU 服务器上完成的工作
- 将现有 Obsidian vault 迁入并与 agent 共享的同步笔记库
- 在一处管理多台电脑上并行的多个 agent 会话

## 场景标签

`编码 Agent` `知识库管理` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16:  AnywhereAI is an open-source, self-hosted personal agent platform for your work, life, and AI agents.
> L99: - **6 tested work agents out of the box.** Adapted and tested with **Claude Code, OpenAI Codex, Cursor, Antigravity
> L150: |**Desktop Client (macOS / Windows / Linux)**|Install on every computer where you work or run agents (all connect 

## 星数曲线

```mermaid
xychart-beta
    title "Fanzy27/AnywhereAI 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 175
    line [7, 22, 51, 73, 81, 96, 106, 125, 138, 160]
```

2026-12-06 7 → 2026-12-17 160（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `214e491a38f7` · [字段定义](../../DATASET.md)*
