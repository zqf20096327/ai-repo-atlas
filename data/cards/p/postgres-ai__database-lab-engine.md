# postgres-ai/database-lab-engine

⭐ 2,827 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/postgres-ai/database-lab-engine) · [官网](https://postgres.ai/products/dblab_engine) · 组织维护

**为 Postgres 提供秒级瘦克隆与分支，加速开发测试**

DBLab Engine 基于 CoW（ZFS/LVM）为任意 PostgreSQL 提供数据库分支与瘦克隆，可在单机上并行运行数十个独立克隆（1 TiB 库约 10 秒克隆），用于搭建 dev/QA/staging 环境、SQL 优化分析（配套 Joe 机器人）与 CI/CD 中的迁移测试。支持物理（pg_basebackup/WAL-G/pgBackRest）与逻辑（dump/restore）两种数据获取，提供 PITR、克隆大版本原地升级、资源配额、Prometheus 监控等；提供 SE（付费，$62/月起）与 CE（免费）两个版本，组件以 Docker 容器打包。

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

- 基于 ZFS/LVM 的瘦克隆，1 TiB 库约 10 秒出克隆
- 支持 PostgreSQL 10–18，物理与逻辑两种数据获取方式
- 克隆大版本原地升级（pg_upgrade --link），提供 UI/API/CLI 三种操作面
- CI/CD 中自动测试数据库变更，覆盖迁移测试

## 适用场景

- 用全尺寸生产级数据搭建开发/QA/staging 环境
- 为 SQL 查询分析与优化提供临时全量数据库克隆
- 在 CI 流水线中自动验证数据库迁移变更
- 快速验证 ChatGPT/LLM 方案是否产生幻觉

## 场景标签

 · 领域:数据库工具/DevOps

## 证据(README 行号)

> L9:  ⚡ Blazing-fast PostgreSQL cloning and branching 🐘
> L38: - Rapidly validate ChatGPT or other LLM concepts, check for hallucinations, and iterate towards effective solutions
> L77:  - Packaged in Docker containers for all components

## 星数曲线

```mermaid
xychart-beta
    title "postgres-ai/database-lab-engine 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2808 --> 2828
    line [2809, 2810, 2811, 2810, 2812, 2813, 2815, 2817, 2819, 2818, 2820, 2822, 2824, 2825, 2826, 2827]
```

2026-11-26 2,809 → 2026-12-25 2,827（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `939835d5f7fb` · [字段定义](../../DATASET.md)*
