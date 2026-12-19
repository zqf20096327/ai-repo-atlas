# wycliffRotich-dev/aethergrid

⭐ 32 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/wycliffRotich-dev/aethergrid) · [官网](https://aethergrid.co.ke/) · 个人维护 · 中文 README

**面向需要审计合规的团队的分布式 AI 工作负载编排控制面**

AetherGrid 提供 AI 工作负载的调度控制面：按资源需求与约束把任务匹配到自有的计算节点，管理排队、调度、运行、重试、取消等完整生命周期。核心机制包括基于时限租约的独占所有权（防止任务双跑）、每条记录强制租户隔离、API key 最小权限、可演练的升级流程，以及所有决策以 ADR 记录供审计。技术栈为 FastAPI + PostgreSQL + React，支持 Docker Compose 运行，MIT 许可。面向银行、公共机构、医疗等需回答审计质询的 AI 平台团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于时限租约的独占所有权与租约身份围栏，防止过期持有者操作任务
- Postgres 层强制租户隔离，读取按调用方租户限定范围
- 除健康探针外所有路由需 API key，扩权操作需显式 scope
- 全部非显而易见决策以 ADR 记录，并提供升级演练机制

## 适用场景

- 在自有算力上调度多团队/多客户的 AI 任务并保持租户隔离
- 节点或 worker 故障后自动恢复任务且不重复执行
- 面向审计场景记录每个任务生命周期事件与时间线
- 升级新版本前在种子数据上演练以避免数据丢失

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L3:  AetherGrid is the control plane for AI workloads. It places work on the compute you already own, and it keeps one r
> L16: AetherGrid takes workloads, matches them against available compute nodes by resource requirements and constraints, 
> L65: For platform and infrastructure teams, one cluster serves several teams

## 星数曲线

```mermaid
xychart-beta
    title "wycliffRotich-dev/aethergrid 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-18", "2026-12-19"]
    y-axis "stars" 17 --> 34
    line [18, 19, 20, 26, 31, 33, 32, 32]
```

2026-11-20 18 → 2026-12-19 32（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4b57177821c9` · [字段定义](../../DATASET.md)*
