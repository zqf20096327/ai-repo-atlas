# postgres-ai/database-lab-engine

⭐ 2,825 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/postgres-ai/database-lab-engine) · [官网](https://postgres.ai/products/dblab_engine) · 组织维护

**为 Postgres 提供秒级分支与瘦克隆，用于开发测试与 CI 迁移验证**

基于写时复制（ZFS/LVM）的 Postgres 数据库分支与瘦克隆引擎：1 TiB 库约 10 秒可克隆出全尺寸副本，单机可并行运行数十个独立克隆。支持物理（pg_basebackup/WAL-G/pgBackRest）与逻辑（dump/restore）两种数据获取方式、PITR、快照保留策略、克隆原地大版本升级等。提供 UI、API 与 CLI，各组件以 Docker 容器打包，支持 PostgreSQL 10–18，云上与本地均可部署；托管云服务场景需在同区域独立 VM 上运行。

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

- 基于 ZFS/LVM 写时复制的秒级瘦克隆与数据库分支
- CI/CD 中自动测试数据库迁移变更
- 克隆支持原地 PostgreSQL 大版本升级（pg_upgrade --link）
- 提供 UI、API、CLI，组件打包为 Docker 容器

## 适用场景

- 用生产级全尺寸数据搭建开发/QA/staging 环境
- 在 CI 流水线中对 100% 的数据库迁移做自动化测试
- 为 SQL 查询分析优化提供临时全尺寸数据克隆
- 快速验证 LLM/ChatGPT 生成方案在真实数据上的效果

## 场景标签

 · 领域:数据库工具/开发测试基础设施

## 证据(README 行号)

> L9:  ⚡ Blazing-fast PostgreSQL cloning and branching 🐘
> L12:  💡 Quickly verify ChatGPT ideas to get rid of hallucinations.
> L50: Thin cloning is fast because it is based on Copy-on-Write (CoW). DBLab employs two technologies for enabling thin c

## 星数曲线

```mermaid
xychart-beta
    title "postgres-ai/database-lab-engine 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2808 --> 2826
    line [2809, 2810, 2811, 2810, 2812, 2813, 2815, 2817, 2819, 2818, 2820, 2822, 2824, 2825, 2825]
```

2026-11-23 2,809 → 2026-12-22 2,825（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `009223e3805e` · [字段定义](../../DATASET.md)*
