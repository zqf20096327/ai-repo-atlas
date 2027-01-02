# Fanzy27/AnywhereAI

⭐ 327 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Fanzy27/AnywhereAI) · 组织维护 · 中文 README

**自托管个人 AI 工作台：统一调度多编码 Agent 并汇总审阅**

开源、自托管的个人 agent 平台，由 Server（建议部署在 24/7 Linux 主机）与多端客户端（macOS/Windows/Linux/iOS/Android）组成。机制：按层级将会话路由到 Chief 与 Project Bot，再分发到本机或 SSH 服务器上的编码 agent（开箱适配 6 种，含 Claude Code、Codex 等）；完成的任务以验收卡形式回到集中 Inbox 审阅；笔记、日程、待办以纯 Markdown 文件为唯一事实源同步存储，Postgres/pgvector 仅作索引；支持 Gmail/IMAP/飞书/Slack/微信等来源的只读监控与自定义 ingest 接入。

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

- 开箱适配 6 种编码 agent，其他实现 ACP 协议的 CLI agent 理论兼容
- 分层会话路由：Chief 与 Project Bot 分发任务至多台机器/SSH 服务器
- 集中 Inbox 审阅：agent 不可直接勾销待办，交付物以验收卡呈现
- 纯 Markdown vault 为事实源，编辑经 5 层校验并支持一键 Undo

## 适用场景

- 在多台电脑和 SSH 服务器上统一管理多个编码 agent 会话
- 把邮件与聊天中的任务自动路由给对应项目 bot 并集中验收
- 用 Markdown 库让人与 agent 共享笔记、日程与项目上下文

## 场景标签

`编码 Agent` `知识库管理` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17:  AnywhereAI is an open-source, self-hosted personal agent platform for your work, life, and AI agents.
> L100: - **6 tested work agents out of the box.** Adapted and tested with **Claude Code, OpenAI Codex, Cursor, Antigravit
> L150: |**Server**|**Recommended on a 24/7 Linux server** (VPS / cloud box / always-on home host); you can also use the l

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `db83660917ed` · [字段定义](../../DATASET.md)*
