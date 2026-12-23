# ohdearquant/lionagi

⭐ 412 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ohdearquant/lionagi) · [官网](https://khive.ai) · 组织维护

**面向开发者的 Python 多智能体编排框架与 li CLI**

lionagi 是一个带治理机制的多智能体编排框架：用 Python 构建 typed、可检查状态的 agent 工作流，或通过 li CLI 运行单 agent、并行扇出与编排器规划 DAG 的流。关键机制包括：Branch/Session/flow/team 等概念组织会话与工作流、运行持久化到 ~/.lionagi/runs/ 并可恢复、按工具调用的权限策略与阻止破坏性命令的 guard hooks、git-worktree 沙箱。CLI 别名以子进程方式启动 provider 自带 CLI，可用订阅登录免 API key。Lion Studio 提供内置 Web UI。v1.0 计划于 2026 年 10 月底左右。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python API 与 li CLI 双入口：单 agent、fanout、DAG flow、team 消息
- 运行持久化到 ~/.lionagi/runs/，支持恢复、重连、监控与定时
- 治理机制：工具调用权限策略、guard hooks、git-worktree 沙箱
- CLI agent（Claude Code/Codex 等）与 API 模型在同一编排图中组合

## 适用场景

- 用 Python 编排多个 specialist agent 的 DAG 工作流
- 在终端直接运行可恢复、可监控的单 agent 任务
- 把订阅制 CLI agent 与 API 模型组合进同一流程
- 需要工具调用权限控制与沙箱编辑的 agent 自动化

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **lionagi is a governed multi-agent orchestration framework.** Build agent
> L10: the terminal with the `li` CLI: single agents, parallel fan-outs, and DAG
> L63: - **You own the loop.** Branches, sessions, and flows are ordinary Python

## 星数曲线

```mermaid
xychart-beta
    title "ohdearquant/lionagi 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-18", "2026-12-23"]
    y-axis "stars" 411 --> 414
    line [413, 412, 412]
```

2026-11-24 413 → 2026-12-23 412（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `337dfed0d688` · [字段定义](../../DATASET.md)*
