# wycliffRotich-dev/aethergrid

⭐ 33 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/wycliffRotich-dev/aethergrid) · [官网](https://aethergrid.co.ke/) · 个人维护

**AI 工作负载分布式编排控制面：租约独占+租户隔离**

以 FastAPI + PostgreSQL + React 构建的分布式 AI 工作负载控制面：按资源需求与约束将作业匹配到自有计算节点，管理 queued/scheduled/running/completed/failed/retried/cancelled 全生命周期。核心机制包括时限租约保证作业单一所有者、数据库级租户隔离、API key 最小权限（含 scope）、以及针对 worker 死亡与过期租约的 reconciliation 恢复循环。升级前可在种子数据上演练。面向在审计要求下运行 AI 的平台/基础设施团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 时限租约与租约身份围栏，保证任一时刻作业只有一个所有者
- Postgres 层强制租户隔离，读写按调用方租户作用域
- 每个非平凡决策以 ADR 记录并附测试，升级可在种子数据上演练
- reconciliation 循环自动修复死 worker 与过期租约留下的不一致状态

## 适用场景

- 一个集群为多个团队/客户提供多租户 AI 作业调度
- 在节点宕机或 worker 重启后可靠恢复作业而不重复执行
- 需要对每次调度与升级决策可审计的平台团队

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  AetherGrid is the control plane for AI workloads. It places work on the compute you already own, and it keeps one r
> L15: AetherGrid takes workloads, matches them against available compute nodes by resource requirements and constraints, 

## 星数曲线

```mermaid
xychart-beta
    title "wycliffRotich-dev/aethergrid 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-11"]
    y-axis "stars" 8 --> 35
    line [10, 14, 16, 18, 19, 20, 26, 31, 33, 33]
```

2026-11-12 10 → 2026-12-11 33（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f4890611f0ee` · [字段定义](../../DATASET.md)*
