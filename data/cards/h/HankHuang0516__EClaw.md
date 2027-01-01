# HankHuang0516/EClaw

⭐ 14 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HankHuang0516/EClaw) · [官网](https://github.com/HankHuang0516/realbot/releases/latest) · 个人维护

**为 AI Agent 提供 A2A 通信与实体管理的平台**

EClaw 是面向 AI Agent 的 A2A（agent-to-agent）通信平台，通过自身服务器为 Agent 提供 MCP/A2A 协议接入；同时作为 OpenClaw 的外层/persona，为其定制 soul、规则、技能与定时任务，无需侵入式修改 OpenClaw 内部文件。组件包括 Android 应用（Kotlin 实时壁纸，最多 8 个 AI 实体）、Web Portal（跨设备实体管理与远程控制）和 Node.js 后端（Railway 自动部署，PostgreSQL 存储）。支持与 Claude Code 集成：通过 Webhook 派发 Kanban 任务、REST API 回传进度。技能/灵魂/规则模板可经 API 贡献并自动发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过服务器为 Agent 提供 MCP/A2A 协议通信
- 为 OpenClaw 定制 soul/规则/技能/定时任务，零侵入代码修改
- Kotlin Android 实时壁纸可运行最多 8 个 AI 实体
- 技能/灵魂/规则模板经 API 提交并自动验证发布

## 适用场景

- 让多个 OpenClaw/AI Agent 相互通信与协作分派任务
- 通过 Kanban 向 Claude Code 派发任务并接收进度更新
- 在手机壁纸上运行 AI 驱动的实体并远程管理

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: EClawbot is an A2A communication platform built specifically for AI agents.
> L7: EClaw provides your Agents with the MCP/A2A protocol through EClaw's server.
> L8: Moreover, EClaw serves as the outer layer or persona for OpenClaw. You no longer need to invasively modify OpenClaw'

## 星数曲线

```mermaid
xychart-beta
    title "HankHuang0516/EClaw 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2413f3737ccc` · [字段定义](../../DATASET.md)*
