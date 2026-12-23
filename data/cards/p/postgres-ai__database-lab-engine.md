# postgres-ai/database-lab-engine

⭐ 2,825 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/postgres-ai/database-lab-engine) · [官网](https://postgres.ai/products/dblab_engine) · 组织维护

**为 Postgres 提供数据库分支与秒级瘦克隆的引擎**

DBLab Engine 是一个 PostgreSQL 数据库分支与瘦克隆引擎：基于 ZFS 或 LVM 的 Copy-on-Write 机制，在数秒内生成全尺寸数据库克隆（1 TiB 约需 10 秒），用于构建开发/QA/staging 环境、SQL 查询分析以及 CI/CD 中的迁移测试。支持 PostgreSQL 10–18，数据来源可对接自建实例及 AWS RDS、GCP Cloud SQL 等托管服务（托管服务需在同区域独立 VM 上运行）。提供 UI、API 与 CLI 三种操作方式，全部组件以 Docker 容器打包。分社区版（免费）与标准版（按月付费），另有 Postgres.ai Console 托管入口。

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

- 基于 ZFS/LVM CoW 的秒级瘦克隆与分支，克隆可持久化并支持自动清理
- CI/CD 数据库迁移测试：自动覆盖迁移变更以降低生产事故风险
- 支持物理（pg_basebackup/WAL-G/pgBackRest）与逻辑（dump/restore）两种数据获取方式
- 克隆可原地升级到更新的 PostgreSQL 大版本（pg_upgrade --link）

## 适用场景

- 用生产级全尺寸数据库快速搭建开发与测试环境
- 在 CI 流水线中自动测试每条数据库迁移
- 为 SQL 查询优化提供临时全量数据副本
- 快速验证 ChatGPT 等 LLM 概念以排查幻觉

## 场景标签

 · 领域:数据库工具/开发测试基础设施

## 证据(README 行号)

> L9:  ⚡ Blazing-fast PostgreSQL cloning and branching 🐘
> L40: For example, cloning a 1 TiB PostgreSQL database takes just about 10 seconds. On a single machine, you can have doz
> L50: Thin cloning is fast because it is based on Copy-on-Write (CoW). DBLab employs two technologies for enabling thin c

## 星数曲线

```mermaid
xychart-beta
    title "postgres-ai/database-lab-engine 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2808 --> 2826
    line [2809, 2810, 2811, 2810, 2812, 2813, 2815, 2817, 2819, 2818, 2820, 2822, 2824, 2825, 2825]
```

2026-11-24 2,809 → 2026-12-23 2,825（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3e3ef990d300` · [字段定义](../../DATASET.md)*
