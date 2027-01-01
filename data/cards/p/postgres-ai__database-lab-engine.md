# postgres-ai/database-lab-engine

⭐ 2,834 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/postgres-ai/database-lab-engine) · [官网](https://postgres.ai/products/dblab_engine) · 组织维护

**为 Postgres 提供数据库分支与秒级瘦克隆，支撑 CI/CD 测试**

DBLab Engine 是一个 Postgres 数据库分支与瘦克隆引擎：基于 ZFS/LVM 的 Copy-on-Write 机制，1 TiB 数据库可在约 10 秒内克隆，单机可并行运行数十个独立克隆。支持物理（pg_basebackup/WAL-G/pgBackRest）与逻辑（dump/restore）两种数据获取方式，提供 PITR、快照保留策略、克隆删除保护、CPU/RAM 资源配额，以及单克隆原地升级到更新 PostgreSQL 主版本的能力。支持 PostgreSQL 10–18，各组件以 Docker 容器打包，提供 UI、API 与 CLI 三种操作方式。适用对象是需要全尺寸类生产环境做开发、QA、staging 与迁移测试的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ZFS/LVM CoW 的秒级瘦克隆，支持快照选择与分支管理
- 物理与逻辑两种数据获取方式，支持部分表/库的逻辑恢复
- 克隆原地大版本升级（pg_upgrade --link），几乎不占额外空间
- Prometheus /metrics、/healthz 与 /status 监控端点，webhook 事件通知

## 适用场景

- 用全尺寸类生产数据搭建 dev/QA/staging 环境
- 在 CI/CD 流水线中自动测试数据库迁移变更
- 为 SQL 查询分析优化提供临时全量数据库克隆
- 快速验证 ChatGPT/LLM 概念，检验结果是否有幻觉

## 场景标签

 · 领域:数据库工具/DevOps

## 证据(README 行号)

> L12:  💡 Quickly verify ChatGPT ideas to get rid of hallucinations.
> L49: Thin cloning is fast because it is based on Copy-on-Write (CoW). DBLab employs two technologies for enabling thin c
> L76:  - Packaged in Docker containers for all components

## 星数曲线

```mermaid
xychart-beta
    title "postgres-ai/database-lab-engine 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2810 --> 2836
    line [2812, 2813, 2815, 2817, 2819, 2818, 2820, 2822, 2824, 2825, 2826, 2827, 2829, 2830, 2833, 2834]
```

2026-12-03 2,812 → 2027-01-01 2,834（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `62cdb48338fc` · [字段定义](../../DATASET.md)*
