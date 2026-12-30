# frankbria/parallel-cc

⭐ 14 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/frankbria/parallel-cc) · 个人维护

**用 git worktree 并行协调多个 Claude Code 会话的 CLI 工具**

面向使用 Claude Code 的开发者的并行会话管理工具：本地模式下自动为后续会话创建隔离 git worktree，通过 SQLite 跟踪会话、心跳监测清理失效会话，并提供文件声明、冲突检测（含 AST 分析）与 MCP 集成。E2B 沙箱模式在隔离云 VM 中无人值守运行长任务（默认 60 分钟），支持多任务并行执行、成本跟踪与结果汇总。依赖 Node.js 20+、git、Claude CLI、gtr、jq；源码安装，无 Docker 途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动 worktree 创建与 SQLite 会话协调、心跳过期检测
- 文件声明与 AST 分析的冲突检测、基于规则的自动修复建议
- E2B 云沙箱中无人值守执行长任务，多任务并行与结果聚合
- MCP 集成，Claude 可查询会话状态并协助 rebase

## 适用场景

- 在同一仓库开多个终端同时运行 Claude Code 会话
- 把长任务放进 E2B 云沙箱无人值守执行
- 多任务并行开发并生成汇总报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: > Coordinate parallel Claude Code sessions using git worktrees + E2B cloud sandboxes for autonomous execution.
> L64: `parallel-cc` automatically detects when you're starting a parallel session and creates an isolated git worktree fo
> L78: - **git** and the **Claude Code CLI** (`claude`)

## 星数曲线

```mermaid
xychart-beta
    title "frankbria/parallel-cc 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d8e24ab5dcf1` · [字段定义](../../DATASET.md)*
