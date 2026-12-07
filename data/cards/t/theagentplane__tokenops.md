# theagentplane/tokenops

⭐ 85 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 组织维护

**面向多 Agent 系统的运行级 Token 预算治理库**

以 Python 包（PyPI 名 agent-tokenops）形式提供的 Token 治理工具：为一次完整的 Agent 运行设置单一预算，在每次模型调用前检查余量，超限时抛出 Halt，除停止外还可通过 10 个内置策略调整下一次调用（mutate/inject）。预算可经 agentplane-control-plane 在多进程间共享，工具调用同样计入开销。另提供 `uvx tokenops doctor` 分析 Claude Code 会话日志中的用量分布，本地运行、不发送数据。不含服务器、数据库与 UI，控制面板由配套项目提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以运行（run）为单位设置预算，每次调用前强制检查，超限抛出 Halt
- 10 个内置治理策略，支持自定义扩展
- 通过 control plane 在多进程间共享同一预算账本（ETag 缓存拉取）
- tokenops doctor 读取本地 Claude Code 会话日志分析用量，不发送数据

## 适用场景

- 为多步骤 Agent 工作流设置总预算，防止费用失控
- 在多个 Agent 进程间共享并强制执行同一预算
- 分析 Claude Code 的用量结构，找出消耗限额的提示

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: TokenOps: one budget for one whole agent run, enforced before every model call
> L34: An AI agent's workflow can run up cost fast: dozens of small, individually
> L155: TokenOps is not a gateway or a tracing dashboard. It governs the **run**, a full agent workflow, and sits alongsid

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-03", "2026-12-07"]
    y-axis "stars" 82 --> 86
    line [83, 84, 85, 85]
```

2026-11-07 83 → 2026-12-07 85（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e950c625fd65` · [字段定义](../../DATASET.md)*
