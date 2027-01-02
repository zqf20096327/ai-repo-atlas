# jasonmassie01/pg_sage

⭐ 18 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/jasonmassie01/pg_sage) · 个人维护

**面向 DBA 的 LLM 驱动 PostgreSQL 监控与优化代理**

以单个 Go 二进制形式运行的 PostgreSQL 14-18 sidecar，通过标准 wire protocol 从 catalog 视图与 pg_stat_statements 采集性能数据，将问题投射为 DBA Cases，并接入 LLM 做深度分析（未配置 LLM 端点时回退到 20+ 条确定性规则）。动作执行采用 Observation→Advisory→Autonomous 信任阶梯，高风险动作需人工批准，附 shadow mode、回滚元数据与验证计划。支持 Lakebase、Cloud SQL、AlloyDB、Aurora、RDS、Neon、Supabase 与自管实例，内嵌 React 仪表盘、REST API、Prometheus 指标与 Slack/PagerDuty 告警。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 索引与配置建议经 8 项检查 + HypoPG 成本估算验证
- 信任阶梯执行器：HIGH 风险动作始终需人工批准，附 shadow mode
- 20+ 确定性规则引擎与 incident playbook（锁、连接耗尽、WAL 风险等）
- CI 中的 lint-migration 迁移审查（exit code 0/1/2，GitHub annotations/SARIF）

## 适用场景

- 在生产 Postgres 上自动发现慢查询、索引缺失与 vacuum 问题并产出可审批的动作
- 以只读 bounded 调查方式分析锁、连接与 WAL 事件
- 在合并前用 CI lint 检查迁移 SQL 的锁与重写风险
- 从一个二进制监控多套数据库的 fleet 并按实例设置信任级别

## 场景标签

 · 领域:数据库运维/可观测性

## 证据(README 行号)

> L50: `pg_stat_statements`, projects issues into DBA **Cases**, and uses an LLM for
> L54: standalone providers can use API keys. A trust-ramped executor proposes or applies typed
> L121: |**Trust-Ramped Executor**|Observation -> Advisory -> Autonomous. Typed actions carry risk tier, guardrails, expir

## 星数曲线

```mermaid
xychart-beta
    title "jasonmassie01/pg_sage 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `796fae213f80` · [字段定义](../../DATASET.md)*
