# tech-team-up/techteamup

⭐ 3 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tech-team-up/techteamup) · [官网](https://techteamup.com) · 组织维护

**自托管的任务管理工具：为人与 AI agent 协作记录工作**

自托管的项目与任务管理系统，面向与 AI agent 协作的个人和团队。用户在任意聊天中让 agent 做事，每件工作归档为任务；每个任务包含独立 agent 会话（保留上下文）、白话记录的操作时间线（可展开查看具体工具调用与结果）和明确状态（需要你/工作中/等待他人/待审阅/完成）。agent 需要决策时以完整上下文呈现并一键回答。通过各 agent 官方接口接入 Claude Code、Codex、OpenClaw、OpenCode、Hermes Agent，不改动 agent 本体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务独立 agent 会话、白话时间线与五态状态流转
- 通过官方接口接入多款 agent，适配器为小型模块可扩展
- 审批与提问：一键批准/逐条决策，附完整上下文
- 安装脚本一条命令（无 root）或 Docker Compose 部署

## 适用场景

- 把散落在聊天里的 agent 工作归档为可追踪任务
- agent 需要人工决策时一键审批并看到全部依据
- 团队多人多 agent 协作时分配与移交任务
- 记录 agent 定时任务（Routines）的每次执行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L40: |Agent|How TechTeamUp connects|Setup|
> L48: TechTeamUp never installs anything into your agent or changes it. It reaches the agent through the interface the ag

## 星数曲线

```mermaid
xychart-beta
    title "tech-team-up/techteamup 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `20d48afe4480` · [字段定义](../../DATASET.md)*
