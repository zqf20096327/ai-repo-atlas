# manti-by/demetra

⭐ 28 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/manti-by/demetra) · 个人维护

**面向开发者的多 AI Agent 软件工厂运行时，覆盖从工单到 PR 流程**

Demetra 定位为 agent 的『bureaucracy』——覆盖在 harness 之上的上下文与工件管理运行时。它将多个 AI agent 编排为自主软件工厂：从 Linear 工单或网页聊天发起工作流，经 OpenCode 驱动的 plan/resolve/build/validate/merge/rebase 多 agent 流水线，到并行代码评审与 CI 修复循环，最终产出经过检查的 pull request。提供任务/聊天统一编排、类型化失败恢复、token 计量与美元成本核算、Git worktree 管理、MCP 工具服务与可选 LangSmith 追踪。以 Python 项目形式提供，依赖 uv 同步安装，需配置 Linear、GitHub 等外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Linear 工单或网页聊天到已过 CI 审查的 PR 的端到端自动化工作流
- OpenCode 驱动多 agent 流水线，Cursor/CodeRabbit 并行评审，类型化失败重试与分类
- 逐次调用的 token 增量、MCP 工具统计与按厂商价目表（OpenRouter/MiniMax/DeepSeek）的成本核算
- 内置 Demetra MCP 服务器、OKF wiki 与可选 LangSmith 全平台追踪

## 适用场景

- 把 Linear 工单自动转化为经过评审和 CI 检查的 pull request
- 在本地以 worktree 隔离方式并行运行多个编码任务
- 按会话统计各 agent 的 token 消耗与美元成本

## 场景标签

`Agent 框架` `多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: Demetra - it's a bureaucracy for agents, context and artifacts management runtime over harness.
> L8: An autonomous software factory to coordinate multiple AI agents around ADLC - from a Linear issue or interactive web
> L15: - **Multi-Agent Pipeline & Typed Recovery**: OpenCode (`--standalone`) drives `plan`, `resolve`, `build`, post-buil

## 星数曲线

```mermaid
xychart-beta
    title "manti-by/demetra 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-24 28 → 2026-12-23 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `17bd7b2fc8ef` · [字段定义](../../DATASET.md)*
