# theagentplane/tokenops

⭐ 85 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 组织维护

**面向 multi-agent 系统的按 run 预算治理库**

为 AI agent 工作流设置单一 run 级预算，在每次模型调用前检查并在超支时抛出 Halt 停止运行，内置 10 条策略，支持跨进程共享账本（经由独立控制面）。另提供 doctor 命令读取本地 Claude Code 会话日志，分析用量构成并给出省钱建议。以 Python 包形式发布（PyPI 名 agent-tokenops），需 Python 3.10+；自身不含服务器、数据库或 UI，控制面需另装 agentplane-control-plane。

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

- 每次模型调用前强制预算检查，超支抛出 Halt
- 10 条内置策略，可自定义扩展
- 跨进程共享预算账本（控制面 + ETag 缓存拉取）
- doctor 命令分析本地会话日志的用量构成，纯本地运行不外发数据

## 适用场景

- 为多步 agent 工作流设置总预算防止账单失控
- 多进程 agent 共享同一预算上限
- 分析 Claude Code 会话日志找出高消耗 prompt 与缓存失效原因

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: TokenOps: one budget for one whole agent run, governed before every model call. In the built-in demo, $2.03 spent i
> L204: TokenOps is not a gateway or a tracing dashboard. It governs the **run**, a full agent workflow, and sits alongsid
> L237: |**TokenOps (this package)**|the governors: policies, pricing, the ledger view, the hook|a server, a database, a U

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-19"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-11-20 84 → 2026-12-19 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `414444395cf5` · [字段定义](../../DATASET.md)*
