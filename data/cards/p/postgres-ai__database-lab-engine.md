# postgres-ai/database-lab-engine

⭐ 2,829 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/postgres-ai/database-lab-engine) · [官网](https://postgres.ai/products/dblab_engine) · 组织维护

**给开发者提供 Postgres 数据库秒级分支与瘦克隆的环境引擎**

基于 Copy-on-Write（ZFS 默认，LVM 可选）的 Postgres 数据库分支与瘦克隆引擎：对数据目录做快照管理，可在约 10 秒内克隆 TiB 级数据库，并在单机并行运行数十个独立克隆。支持物理（pg_basebackup/WAL-G/pgBackRest）与逻辑（dump/restore）数据获取、PITR、保留策略、克隆级大版本原地升级，提供 UI、API、CLI 三种操作方式，全部组件以 Docker 容器打包。分社区版（免费）与标准版（付费，起步 $62/月）。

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

- 基于 ZFS/LVM CoW 的秒级瘦克隆与数据库分支
- 支持 PG 10–18，兼容自管与 AWS RDS、GCP Cloud SQL、Supabase 等托管服务
- 物理/逻辑两种数据供给方式及 PITR、克隆大版本原地升级
- 提供 UI、API、CLI，全部组件以 Docker 容器分发

## 适用场景

- 用生产级全量数据库搭建 dev/QA/staging 环境
- 在 CI/CD 中自动测试全部数据库迁移变更
- 为 SQL 查询分析优化提供临时全尺寸克隆
- 快速验证 ChatGPT 等 LLM 概念以核查幻觉

## 场景标签

 · 领域:数据库工具/开发测试基础设施

## 证据(README 行号)

> L9:  ⚡ Blazing-fast PostgreSQL cloning and branching 🐘
> L38: - Rapidly validate ChatGPT or other LLM concepts, check for hallucinations, and iterate towards effective solutions

## 星数曲线

```mermaid
xychart-beta
    title "postgres-ai/database-lab-engine 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2809 --> 2830
    line [2810, 2811, 2810, 2812, 2813, 2815, 2817, 2819, 2818, 2820, 2822, 2824, 2825, 2826, 2827, 2829, 2829]
```

2026-11-29 2,810 → 2026-12-28 2,829（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cc83b5af82b3` · [字段定义](../../DATASET.md)*
