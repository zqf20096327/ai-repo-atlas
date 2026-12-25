# runkora/kora

⭐ 171 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/runkora/kora) · [官网](https://runkora.io) · 组织维护

**在自有 Kubernetes 集群上运行和治理 agent 工厂的控制面**

kora 是一个开源控制面，用于在生产环境的 Kubernetes 集群上运行 agent 工厂。针对笔记本上 agent 以开发者凭据运行且缺乏审计记录的问题，kora 为每个 agent 提供身份、策略、凭据、触发器、沙箱与预算：agent 在各自沙箱中持久运行，行为逐条经策略评估，出站调用由 kora 拦截并注入限时限定范围的凭据。它运行用户已有的 agent harness（如 Claude Code），自身不构成 agent 框架或模型路由器。本地可用 k3d 集群快速试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立身份，委托模式不超过发起者的权限
- 出站调用拦截并注入 just-in-time 凭据，agent 不直接持有凭据
- 支持 webhook、队列、定时、API 与人工触发，带人工审批门
- 提供 agent 数量、运行状态、token 用量与按 agent 花费的 console

## 适用场景

- 在自有集群上规模化运行多个自治编码 agent
- Autofix：查找 bug 并以 PR 形式修复
- SRE：分诊告警、提议修复、清理集群成本
- Feature：将需求转为规格并拆分任务逐个实现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: kora is an open source control plane for running agent factories in production. An agent on a laptop runs with its d
> L13: kora is not an agent framework, a model router, or an LLM wrapper. It runs the agent harnesses you already use, suc

## 星数曲线

```mermaid
xychart-beta
    title "runkora/kora 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 67 --> 180
    line [76, 78, 103, 102, 105, 106, 114, 134, 154, 163, 165, 166, 167, 168, 169, 170, 171, 171]
```

2026-11-26 76 → 2026-12-25 171（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b35e1e9dd874` · [字段定义](../../DATASET.md)*
