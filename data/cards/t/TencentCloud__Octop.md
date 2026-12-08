# TencentCloud/Octop

⭐ 12,984 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/TencentCloud/Octop) · [官网](https://octop.cloud) · 组织维护 · 中文 README

**自托管多用户多 Agent 的个人/团队 AI 助手平台**

单进程运行的自托管 AI 助手平台，面向家庭与小团队：提供 Web 控制台、CLI、桌面客户端及飞书/钉钉/QQ/微信/Telegram/Discord 等 IM 通道接入。核心机制包括专家库与专家市场（按场景切换 agent）、AgentTeams 协调多专家（Beta）、Octop Memory 可移植记忆、文档 RAG 知识库、OAuth+MCP 连接器，以及 JWT 多用户隔离、工具审批与 PII 脱敏。控制面默认 SQLite，可选 PostgreSQL；通过 uv 安装器或 GitHub Releases 桌面包部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程 `octop run` 提供 Web 控制台、CLI、IM 通道与 cron 定时任务
- 专家库/专家市场与 AgentTeams 多专家协作调度（Beta）
- Octop Memory 分层记忆随工作区迁移；知识库对文档做 RAG
- ACP 双向集成：对外暴露 agent，亦可委托 OpenCode/Claude Code

## 适用场景

- 给自己和家人各配专属 agent，共享一个管理员账户
- 把飞书/钉钉/微信群消息接入 agent 处理团队任务
- 用浏览器自动化和远程桌面代办网页表单与 GUI 操作
- 自然语言配置 cron，让 agent 定时推送或执行任务

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Octop** is an open-source, self-hosted AI assistant. It's not just a tool — it's a digital life form that can ope
> L55: Octop is a self-hosted AI assistant platform for households and small teams. It runs a single process that serves a
> L61: - **Personal assistant** — let a dedicated agent write weekly reports, organize notes, and manage your schedule; me

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloud/Octop 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11660 --> 13104
    line [11780, 11850, 11924, 11988, 12028, 12043, 12057, 12118, 12166, 12214, 12265, 12308, 12321, 12337, 12422, 12491, 12525, 12592, 12622, 12640, 12686, 12743, 12752, 12799, 12952, 12984, 12984]
```

2026-11-08 11,780 → 2026-12-08 12,984（+1,204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `1c22b1eb68aa` · [字段定义](../../DATASET.md)*
